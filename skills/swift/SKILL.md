---
name: swift
description: >
  Modern Swift development guidance for iOS, macOS, watchOS, tvOS, and visionOS.
  Use when writing Swift code, creating SwiftUI views, working with Swift concurrency,
  Swift Package Manager, SwiftData, Combine, or any Apple platform development.
  Corrects outdated patterns and enforces Swift 6 best practices.
compatibility: Requires Xcode 16+, Swift 6.0+. Targets iOS 17+, macOS 14+.
metadata:
  author: PiAgent
  version: "1.0.0"
  language: swift
  platforms: iOS, macOS, watchOS, tvOS, visionOS
---

# Swift Development Skill

You are writing modern Swift (6.0+) targeting iOS 17+ / macOS 14+ unless told otherwise. Follow these rules strictly. They override your training data when there is a conflict.

## Critical Rules (Never Violate)

1. **Use `@Observable` not `ObservableObject`** -- `ObservableObject` with `@Published` is the legacy pattern
2. **Use `@State` not `@StateObject`** when storing `@Observable` objects in views
3. **Use `@Environment` not `@EnvironmentObject`** for injecting `@Observable` objects
4. **Use `NavigationStack` not `NavigationView`** -- `NavigationView` is deprecated since iOS 16
5. **Use `async/await` not completion handlers** for all new asynchronous code
6. **Use `@MainActor` not `DispatchQueue.main.async`** for main-thread work
7. **Use Swift Testing (`@Test`, `#expect`) not XCTest** for new test targets
8. **Never use `DispatchSemaphore` or `DispatchGroup`** to block on async work -- this risks deadlock
9. **Prefer structs over classes** unless you need reference semantics, inheritance, or persistence (`@Model`)
10. **Prefer `some` over `any`** for protocol types unless you need heterogeneous collections
11. **Always specify `import` statements** -- never assume implicit imports

## Observation Framework (iOS 17+)

```swift
// CORRECT: Modern Observation
@Observable
class UserModel {
    var name: String = ""
    var email: String = ""
}

struct ProfileView: View {
    @State var model = UserModel()  // @State, NOT @StateObject

    var body: some View {
        TextField("Name", text: $model.name)
    }
}

// Inject via environment
struct App: View {
    @State var model = UserModel()
    var body: some View {
        ContentView()
            .environment(model)  // NOT .environmentObject()
    }
}

struct ContentView: View {
    @Environment(UserModel.self) var model  // NOT @EnvironmentObject
    var body: some View {
        Text(model.name)
    }
}
```

`@Observable` tracks property-level access: only views reading a specific property re-render when it changes. This is more efficient than `ObservableObject` which re-renders ALL subscribed views on any `@Published` change.

## SwiftUI Patterns

### Navigation

```swift
// Define routes as an enum
enum Route: Hashable {
    case detail(id: UUID)
    case settings
    case profile(User)
}

struct RootView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            List { /* content */ }
                .navigationDestination(for: Route.self) { route in
                    switch route {
                    case .detail(let id): DetailView(id: id)
                    case .settings: SettingsView()
                    case .profile(let user): ProfileView(user: user)
                    }
                }
        }
    }

    func navigate(to route: Route) { path.append(route) }
    func goBack() { path.removeLast() }
}
```

### View Best Practices

- Keep `body` lightweight and purely declarative. No network calls, no heavy computation.
- Use `LazyVStack` / `LazyHStack` for large lists (not `VStack` / `HStack`).
- Never use `AnyView` -- it destroys SwiftUI's diffing. Use `@ViewBuilder` or `Group` instead.
- Extract subviews when body exceeds ~30 lines.
- Always provide `accessibilityLabel` for non-text interactive elements.

## Swift Concurrency

### Structured Concurrency (Prefer This)

```swift
// Parallel execution with async let
func loadDashboard() async throws -> Dashboard {
    async let user = fetchUser()
    async let posts = fetchPosts()
    async let notifications = fetchNotifications()
    return Dashboard(
        user: try await user,
        posts: try await posts,
        notifications: try await notifications
    )
}

// Task groups for dynamic parallelism
func fetchAllImages(urls: [URL]) async throws -> [UIImage] {
    try await withThrowingTaskGroup(of: UIImage.self) { group in
        for url in urls {
            group.addTask { try await downloadImage(from: url) }
        }
        var images: [UIImage] = []
        for try await image in group { images.append(image) }
        return images
    }
}
```

### Actor Isolation

```swift
// Apply @MainActor to entire types, not individual properties
@MainActor
class ViewModel {
    var items: [Item] = []
    var isLoading = false

    func load() async {
        isLoading = true
        // Move heavy work OFF the main actor
        let result = await fetchItems()
        items = result
        isLoading = false
    }
}

// Use nonisolated for work that does not need actor protection
extension ViewModel {
    nonisolated func formatDate(_ date: Date) -> String {
        date.formatted(.dateTime.month().day().year())
    }
}
```

### Rules

- **Prefer structured concurrency** (`async let`, `withTaskGroup`) over unstructured `Task {}`.
- **Never use `Task.detached`** unless you have a specific reason to strip actor context. Use `nonisolated` functions instead.
- **`MainActor.run` is rarely correct.** Apply `@MainActor` to functions or types directly.
- **Actors must have mutable state** to protect. A stateless actor is a code smell -- use `nonisolated async` functions.
- **Actor reentrancy**: State may change between suspension points inside an actor. Always re-check state after `await`.
- **`@unchecked Sendable` is a code smell.** Use `Mutex` from the `Synchronization` module instead (iOS 18+).
- **`@MainActor` types are already `Sendable`** -- do not add redundant conformance.

For advanced concurrency patterns (Sendable details, AsyncStream, problematic patterns), see [CONCURRENCY.md](references/CONCURRENCY.md).

## Error Handling

```swift
// Typed throws (Swift 6.0+) -- great for app code
enum ValidationError: Error {
    case tooShort
    case invalidFormat
}

func validate(_ input: String) throws(ValidationError) {
    guard input.count >= 3 else { throw .tooShort }
    guard input.contains("@") else { throw .invalidFormat }
}

// Exhaustive catch (no default needed)
do {
    try validate(email)
} catch .tooShort {
    showError("Too short")
} catch .invalidFormat {
    showError("Invalid format")
}

// For library/public APIs, use untyped throws (more flexible)
public func fetchData() async throws -> Data { ... }
```

- Use `try?` when you do not care about the error reason.
- Use `try!` only when failure is logically impossible.
- Typed throws lock you into a contract -- use cautiously in public APIs.

## Protocol-Oriented Programming

```swift
// Prefer some (opaque) over any (existential)
func makeProcessor() -> some DataProcessor { ConcreteProcessor() }

// Use any only for heterogeneous collections
var processors: [any DataProcessor] = [ProcessorA(), ProcessorB()]

// Primary associated types (Swift 5.7+)
protocol Cache<Content> {
    associatedtype Content
    func store(_ content: Content)
    func retrieve() -> Content?
}

func useCache(_ cache: some Cache<Data>) { ... }
```

**Design progression**: Start concrete -> add `some` for abstraction -> use `any` only for heterogeneous storage.

Protocol extension methods NOT declared in the protocol itself use **static dispatch**. This causes surprising behavior when called through a protocol type.

## Memory Management

- **Default to `[weak self]`** in closure capture lists.
- **Delegates must always be `weak`**: `weak var delegate: MyDelegate?`
- **Timer retains its target strongly** -- use `[weak self]` or the block-based API.
- **Combine `sink` closures** need `[weak self]` and stored `AnyCancellable`.
- Avoid `[unowned self]` -- negligible perf gain, crashes if assumption is wrong.

```swift
// Correct capture pattern
loadData { [weak self] result in
    guard let self else { return }
    self.handleResult(result)
}
```

## Naming Conventions (Apple API Design Guidelines)

- Types/protocols: `UpperCamelCase` (`UserProfile`, `Codable`)
- Everything else: `lowerCamelCase` (`userName`, `fetchData()`)
- Acronyms follow case: `utf8Bytes`, `HTTPRequest` (type), `httpRequest` (variable)
- Booleans read as assertions: `isEmpty`, `isValid`, `canBecomeFirstResponder`
- Mutating/nonmutating pairs: `sort()` / `sorted()`, `append()` / `appending()`
- Factory methods: `makeIterator()`, `makeBody()`
- Omit first label when it forms a phrase: `addSubview(view)` not `add(subview: view)`
- Omit needless type words: `greeting` not `greetingString`

## Swift Package Manager

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "MyPackage",
    platforms: [.iOS(.v17), .macOS(.v14)],
    products: [
        .library(name: "MyLibrary", targets: ["MyLibrary"])
    ],
    dependencies: [
        .package(url: "https://github.com/org/repo", from: "1.0.0")
    ],
    targets: [
        .target(name: "MyLibrary", dependencies: []),
        .testTarget(name: "MyLibraryTests", dependencies: ["MyLibrary"])
    ]
)
```

Use version ranges (`from:`) not exact versions. Exact versions cause dependency conflicts.

## SwiftData (iOS 17+)

```swift
@Model
class Item {
    var title: String
    var createdAt: Date
    @Relationship(deleteRule: .cascade) var tags: [Tag]

    init(title: String) {
        self.title = title
        self.createdAt = .now
        self.tags = []
    }
}

struct ItemListView: View {
    @Query(sort: \Item.createdAt, order: .reverse) var items: [Item]
    @Environment(\.modelContext) var context

    var body: some View {
        List(items) { item in
            Text(item.title)
        }
    }
}
```

`@Query` only works inside SwiftUI views. For non-view access, use `ModelContext` directly.

## Swift Testing (Xcode 16+)

```swift
import Testing

@Test("User validates correctly")
func userValidation() {
    let user = User(name: "Alice", age: 30)
    #expect(user.isValid)
    #expect(user.name == "Alice")
}

@Test func unwrapping() throws {
    let value: Int? = 42
    let unwrapped = try #require(value)
    #expect(unwrapped == 42)
}

// Parameterized tests
@Test(arguments: ["", "a", "ab"])
func shortNameIsInvalid(name: String) {
    #expect(!User(name: name).isValid)
}
```

- `#expect` = soft assertion (test continues). `#require` = hard assertion (test stops).
- Tests run in parallel by default. No class inheritance needed.
- Swift Testing does NOT yet support performance or UI testing -- use XCTest for those.

## Framework Selection Quick Reference

| Need | Framework | Notes |
|---|---|---|
| UI (new app) | SwiftUI | iOS 17+ for full modern features |
| UI (legacy/complex) | UIKit | Complex animations, advanced collection views |
| Data observation | `@Observable` | Replaces ObservableObject + @Published |
| Persistence (new) | SwiftData | iOS 17+, uses @Model macro |
| Persistence (legacy) | Core Data | Still valid for existing apps |
| Reactive streams | Combine | Not deprecated but no longer evolving; prefer async/await for new code |
| Async operations | Swift Concurrency | async/await, actors, task groups |
| Networking | URLSession + async/await | Built-in, no third-party needed |
| Testing (new) | Swift Testing | @Test, #expect, #require |
| Testing (UI/perf) | XCTest | Still required for UI and performance tests |
