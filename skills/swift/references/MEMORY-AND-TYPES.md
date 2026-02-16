# Memory Management and Type System Reference

Load this reference when dealing with retain cycles, capture lists, struct vs class decisions, or protocol-oriented design patterns.

## Struct vs Class Decision

### Use Struct (Default)
- Value semantics: copies are independent
- No ARC overhead, stack-allocated (unless boxed by protocol existential)
- Thread-safe by default
- Good for: data models, configuration, coordinates, colors, small types

### Use Class When
- You need reference identity (`===`)
- You need inheritance
- You need shared mutable state (with proper synchronization)
- SwiftData `@Model` requires class
- Interop with Objective-C requires class
- Deinit cleanup is needed (`deinit {}`)

### Copy-on-Write
Swift optimizes collection types (`Array`, `Dictionary`, `Set`, `String`) with copy-on-write. The actual copy only happens when the copy is mutated. Custom large structs do NOT get this optimization automatically.

## Retain Cycle Patterns and Fixes

### Pattern 1: Closure Stored as Property
```swift
// RETAIN CYCLE: self -> closure -> self
class DataManager {
    var onComplete: (() -> Void)?

    func start() {
        onComplete = {
            self.finish()  // Strong capture of self
        }
    }
}

// FIX: Weak capture
onComplete = { [weak self] in
    self?.finish()
}
```

### Pattern 2: Delegate
```swift
// RETAIN CYCLE: parent -> child -> parent
class Parent {
    let child = Child()
    func setup() { child.delegate = self }
}

class Child {
    var delegate: ParentDelegate?  // Strong reference!
}

// FIX: Weak delegate
class Child {
    weak var delegate: ParentDelegate?
}
```

### Pattern 3: Timer
```swift
// RETAIN CYCLE: self -> timer (via RunLoop) -> self
class Poller {
    var timer: Timer?

    func start() {
        timer = Timer.scheduledTimer(
            timeInterval: 1.0,
            target: self,        // Timer retains target strongly
            selector: #selector(tick),
            userInfo: nil,
            repeats: true
        )
    }
}

// FIX: Use block-based API with weak capture
timer = Timer.scheduledTimer(withTimeInterval: 1.0, repeats: true) { [weak self] _ in
    self?.tick()
}

// BETTER FIX: Use Swift Concurrency
func startPolling() async {
    while !Task.isCancelled {
        try? await Task.sleep(for: .seconds(1))
        await tick()
    }
}
```

### Pattern 4: Combine Subscription
```swift
// RETAIN CYCLE: self -> cancellable -> sink closure -> self
class ViewModel {
    var cancellables = Set<AnyCancellable>()

    func observe() {
        publisher
            .sink { value in
                self.handle(value)  // Strong capture
            }
            .store(in: &cancellables)
    }
}

// FIX:
.sink { [weak self] value in
    self?.handle(value)
}
```

### Pattern 5: NotificationCenter
```swift
// Closure-based observer retains captured objects
let token = NotificationCenter.default.addObserver(
    forName: .someNotification,
    object: nil,
    queue: .main
) { [weak self] notification in  // Must use weak self
    self?.handleNotification(notification)
}

// Always remove observer
deinit {
    NotificationCenter.default.removeObserver(token)
}

// BETTER: Use async notification stream (iOS 15+)
for await _ in NotificationCenter.default.notifications(named: .someNotification) {
    handleNotification()
}
```

## Weak vs Unowned

| | `weak` | `unowned` |
|---|---|---|
| Type | Always `Optional` | Non-optional |
| On dealloc | Set to `nil` | **Crash** if accessed |
| Performance | Negligible overhead | Negligible gain |
| Safety | Safe | Unsafe |
| **Recommendation** | **Default choice** | Avoid unless lifetime is guaranteed |

The only valid use case for `unowned` is when a child object is guaranteed to be deallocated before or with its parent, AND the performance difference matters (it almost never does).

## Protocol-Oriented Design Patterns

### Start Concrete, Add Abstraction Later
```swift
// Step 1: Start concrete
struct UserRepository {
    func fetch(id: UUID) async throws -> User { ... }
}

// Step 2: Extract protocol when you need testability or multiple implementations
protocol UserFetching {
    func fetch(id: UUID) async throws -> User
}

struct UserRepository: UserFetching { ... }
struct MockUserRepository: UserFetching { ... }
```

### Protocol Extension Dispatch Trap
```swift
protocol Animal {
    func speak() -> String  // Required
}

extension Animal {
    func speak() -> String { "..." }   // Default
    func describe() -> String { "I am an animal" }  // NOT in protocol
}

struct Dog: Animal {
    func speak() -> String { "Woof" }
    func describe() -> String { "I am a dog" }
}

let dog = Dog()
dog.speak()           // "Woof" (dynamic dispatch -- correct)
dog.describe()        // "I am a dog" (static dispatch -- correct)

let animal: any Animal = Dog()
animal.speak()        // "Woof" (dynamic dispatch -- correct)
animal.describe()     // "I am an animal" (STATIC dispatch -- surprise!)
```

Methods declared ONLY in extensions (not in the protocol itself) always use the extension implementation when called through a protocol type. This is a major source of bugs.

### Constrained Extensions
```swift
// Add functionality only when conditions are met
extension Collection where Element: Numeric {
    var total: Element {
        reduce(0, +)
    }
}

extension Sequence where Element: Hashable {
    var unique: [Element] {
        var seen = Set<Element>()
        return filter { seen.insert($0).inserted }
    }
}
```

## Noncopyable Types (~Copyable, Swift 6+)

For unique resources that must not be duplicated:

```swift
struct FileHandle: ~Copyable {
    private let fd: Int32

    init(path: String) throws {
        fd = open(path, O_RDONLY)
        guard fd >= 0 else { throw FileError.cannotOpen }
    }

    consuming func close() {
        Darwin.close(fd)
    }

    deinit {
        Darwin.close(fd)
    }
}

// Usage: ownership is transferred, not copied
let handle = try FileHandle(path: "/tmp/data")
process(handle)  // handle is consumed, cannot be used after this
```

Use for: file handles, network connections, GPU resources, database transactions -- any resource where duplication would cause bugs.

## Codable Best Practices

```swift
// Standard Codable
struct User: Codable {
    let id: UUID
    let name: String
    let createdAt: Date

    // Custom keys (only when JSON differs from Swift names)
    enum CodingKeys: String, CodingKey {
        case id
        case name
        case createdAt = "created_at"
    }
}

// Decoder configuration
let decoder = JSONDecoder()
decoder.dateDecodingStrategy = .iso8601
decoder.keyDecodingStrategy = .convertFromSnakeCase  // Alternative to CodingKeys

// Encoding
let encoder = JSONEncoder()
encoder.dateEncodingStrategy = .iso8601
encoder.outputFormatting = [.prettyPrinted, .sortedKeys]
```

Use `keyDecodingStrategy = .convertFromSnakeCase` to avoid writing `CodingKeys` for simple snake_case -> camelCase mapping.
