# Advanced Swift Concurrency Reference

Load this reference when dealing with complex concurrency patterns, Sendable conformance issues, AsyncStream usage, or debugging data-race problems.

## Sendable Conformance Rules

### Automatically Sendable
- Value types (structs, enums) where ALL stored properties are Sendable
- Actors (always Sendable by design)
- `@MainActor`-isolated types (already Sendable -- do NOT add redundant conformance)
- `final class` with only immutable (`let`) Sendable stored properties

### Never Automatically Sendable
- Non-final classes (subclass could add mutable state)
- Classes with `var` properties
- Types with non-Sendable stored properties

### Making Types Sendable

```swift
// Option 1: Ensure all properties are immutable and Sendable
final class Config: Sendable {
    let apiKey: String
    let timeout: TimeInterval
    init(apiKey: String, timeout: TimeInterval) {
        self.apiKey = apiKey
        self.timeout = timeout
    }
}

// Option 2: Use Mutex for mutable state (iOS 18+)
import Synchronization

final class Counter: Sendable {
    let _count = Mutex(0)

    var count: Int { _count.withLock { $0 } }
    func increment() { _count.withLock { $0 += 1 } }
}

// Option 3 (LAST RESORT): @unchecked Sendable
// Only when you guarantee thread safety through external means
final class LegacyWrapper: @unchecked Sendable {
    private let lock = NSLock()
    private var _value: Int = 0
    // You are responsible for all synchronization
}
```

## AsyncStream Patterns

### Bridging Delegate/Callback APIs

```swift
func locationUpdates() -> AsyncStream<CLLocation> {
    AsyncStream { continuation in
        let delegate = LocationDelegate(
            onUpdate: { location in
                continuation.yield(location)
            },
            onFinish: {
                continuation.finish()
            }
        )

        continuation.onTermination = { _ in
            delegate.stopUpdating()
        }

        delegate.startUpdating()
    }
}

// Usage
for await location in locationUpdates() {
    updateMap(with: location)
}
```

### Critical Limitation
An `AsyncStream` CANNOT be consumed from multiple tasks simultaneously. This causes a fatal error. If you need multicast, use a custom solution or third-party library.

### AsyncThrowingStream

```swift
func networkEvents() -> AsyncThrowingStream<Event, Error> {
    AsyncThrowingStream { continuation in
        let connection = WebSocket(url: endpoint)
        connection.onMessage = { continuation.yield($0) }
        connection.onError = { continuation.finish(throwing: $0) }
        connection.onClose = { continuation.finish() }
        continuation.onTermination = { _ in connection.disconnect() }
        connection.connect()
    }
}
```

## 15 Problematic Concurrency Patterns

### 1. Split Isolation
```swift
// BAD: Mixed isolation on same type
class ViewModel {
    @MainActor var items: [Item] = []    // MainActor
    var cache: [String: Data] = [:]       // nonisolated
}

// GOOD: Uniform isolation
@MainActor
class ViewModel {
    var items: [Item] = []
    var cache: [String: Data] = [:]
}
```

### 2. Task.detached Overuse
```swift
// BAD: Strips priority, task-locals, actor context
Task.detached {
    let data = await self.processData()
    await MainActor.run { self.items = data }
}

// GOOD: Use nonisolated for background work
nonisolated func processData() async -> [Item] { ... }

// Then from @MainActor context:
let data = await processData()
items = data
```

### 3. MainActor.run Instead of Isolation
```swift
// BAD: Bypasses type safety
func loadData() async {
    let items = await fetchItems()
    await MainActor.run {
        self.items = items  // What if self isn't MainActor?
    }
}

// GOOD: Apply isolation directly
@MainActor
func loadData() async {
    let items = await fetchItems()
    self.items = items
}
```

### 4. Actor Reentrancy Bug
```swift
actor ImageCache {
    var cache: [URL: UIImage] = [:]

    // BAD: State may change during await
    func image(for url: URL) async throws -> UIImage {
        if let cached = cache[url] { return cached }
        let image = try await downloadImage(url)  // Another call might start here
        cache[url] = image  // Might overwrite a different download's result
        return image
    }

    // GOOD: Check state after await
    func image(for url: URL) async throws -> UIImage {
        if let cached = cache[url] { return cached }
        let image = try await downloadImage(url)
        // Re-check: another task might have filled this while we awaited
        if let cached = cache[url] { return cached }
        cache[url] = image
        return image
    }
}
```

### 5. Blocking on Async Work
```swift
// BAD: Deadlock risk with Swift concurrency's cooperative thread pool
let semaphore = DispatchSemaphore(value: 0)
Task {
    await doWork()
    semaphore.signal()
}
semaphore.wait()  // May deadlock -- blocks a cooperative thread

// GOOD: Use async/await throughout
let result = await doWork()
```

## Swift 6.2 Approachable Concurrency

### Default Main Actor Isolation
New Xcode projects use `defaultIsolation = MainActor` by default. All code is `@MainActor` unless you explicitly opt out.

### Opting Out
```swift
// Mark types as nonisolated to run off main actor
nonisolated class DataProcessor {
    func heavyWork() async -> Result { ... }
}

// Or mark individual functions
@MainActor
class ViewModel {
    nonisolated func formatData(_ data: Data) -> String { ... }
}
```

### @concurrent Attribute
```swift
// Explicitly run on background thread (Swift 6.2)
@concurrent
func decodeJSON(_ data: Data) throws -> Model {
    try JSONDecoder().decode(Model.self, from: data)
}
```

Use `@concurrent` for CPU-heavy work: JSON decoding, image processing, file I/O, data transformation. Do NOT use it for quick property access or simple formatting.

## Mutex (Synchronization Module, iOS 18+)

```swift
import Synchronization

// Thread-safe counter without actors
final class Stats: Sendable {
    let requestCount = Mutex(0)
    let errors = Mutex<[Error]>([])

    func recordRequest() {
        requestCount.withLock { $0 += 1 }
    }

    func recordError(_ error: Error) {
        errors.withLock { $0.append(error) }
    }

    var totalRequests: Int {
        requestCount.withLock { $0 }
    }
}
```

Mutex is the preferred replacement for:
- `NSLock` / `os_unfair_lock`
- `DispatchQueue` used as a lock
- `@unchecked Sendable` with manual locking

It is `Sendable` unconditionally, has near-zero overhead in uncontended cases, and provides compile-time safety.
