# SwiftUI Patterns Reference

Load this reference when building SwiftUI views, handling navigation, managing state, or integrating with UIKit.

## State Management Decision Tree

| Scenario | Property Wrapper | Notes |
|---|---|---|
| Simple value owned by view | `@State` | Strings, numbers, booleans |
| Observable object owned by view | `@State` | With `@Observable` class |
| Observable object from parent | `@Environment` | Injected via `.environment()` |
| Value from parent (two-way) | `@Binding` | Parent owns, child modifies |
| Value from environment | `@Environment(\.keyPath)` | System values: colorScheme, locale |
| SwiftData query | `@Query` | Only inside SwiftUI views |
| App-level storage | `@AppStorage` | UserDefaults-backed |
| Scene-level storage | `@SceneStorage` | Scene state restoration |

### NEVER use these with @Observable
- `@StateObject` -- legacy, for `ObservableObject` only
- `@ObservedObject` -- legacy, for `ObservableObject` only
- `@EnvironmentObject` -- legacy, for `ObservableObject` only

## Navigation Patterns

### Basic NavigationStack

```swift
struct ContentView: View {
    @State private var path = NavigationPath()

    var body: some View {
        NavigationStack(path: $path) {
            List(items) { item in
                NavigationLink(value: item) {
                    ItemRow(item: item)
                }
            }
            .navigationDestination(for: Item.self) { item in
                ItemDetailView(item: item)
            }
            .navigationTitle("Items")
        }
    }
}
```

### Router Pattern (Recommended for Complex Apps)

```swift
enum AppRoute: Hashable {
    case home
    case detail(Item)
    case settings
    case profile(User)
}

@Observable
class Router {
    var path = NavigationPath()

    func push(_ route: AppRoute) { path.append(route) }
    func pop() { path.removeLast() }
    func popToRoot() { path = NavigationPath() }
}

struct RootView: View {
    @State var router = Router()

    var body: some View {
        NavigationStack(path: $router.path) {
            HomeView()
                .navigationDestination(for: AppRoute.self) { route in
                    switch route {
                    case .home: HomeView()
                    case .detail(let item): DetailView(item: item)
                    case .settings: SettingsView()
                    case .profile(let user): ProfileView(user: user)
                    }
                }
        }
        .environment(router)
    }
}
```

### Tab-Based Navigation

```swift
struct MainTabView: View {
    @State private var selectedTab = 0

    var body: some View {
        TabView(selection: $selectedTab) {
            Tab("Home", systemImage: "house", value: 0) {
                NavigationStack { HomeView() }
            }
            Tab("Search", systemImage: "magnifyingglass", value: 1) {
                NavigationStack { SearchView() }
            }
            Tab("Profile", systemImage: "person", value: 2) {
                NavigationStack { ProfileView() }
            }
        }
    }
}
```

## Sheets and Alerts

```swift
struct ParentView: View {
    @State private var showingSheet = false
    @State private var showingAlert = false
    @State private var selectedItem: Item?

    var body: some View {
        Button("Show Sheet") { showingSheet = true }
            .sheet(isPresented: $showingSheet) {
                SheetContent()
            }
            // Item-based sheet (shows when selectedItem is non-nil)
            .sheet(item: $selectedItem) { item in
                ItemDetail(item: item)
            }
            .alert("Confirm", isPresented: $showingAlert) {
                Button("Cancel", role: .cancel) {}
                Button("Delete", role: .destructive) { delete() }
            } message: {
                Text("Are you sure?")
            }
    }
}
```

## Performance Patterns

### Lazy Loading
```swift
// BAD: Loads all items at once
ScrollView {
    VStack {
        ForEach(items) { item in ItemRow(item: item) }
    }
}

// GOOD: Only renders visible items
ScrollView {
    LazyVStack {
        ForEach(items) { item in ItemRow(item: item) }
    }
}
```

### Avoiding Unnecessary Re-renders
```swift
// BAD: Entire view re-renders when any model property changes (ObservableObject)
// GOOD: @Observable only re-renders views that read changed properties

// Extract expensive subviews
struct ExpensiveView: View {
    let data: ProcessedData  // Value type = only re-renders if data changes

    var body: some View {
        // Complex rendering
    }
}
```

### Equatable Optimization
```swift
struct ItemRow: View, Equatable {
    let item: Item

    static func == (lhs: ItemRow, rhs: ItemRow) -> Bool {
        lhs.item.id == rhs.item.id && lhs.item.title == rhs.item.title
    }

    var body: some View {
        Text(item.title)
    }
}
```

## UIKit Interop

### Embed UIKit in SwiftUI
```swift
struct MapView: UIViewRepresentable {
    let coordinate: CLLocationCoordinate2D

    func makeUIView(context: Context) -> MKMapView {
        MKMapView()
    }

    func updateUIView(_ uiView: MKMapView, context: Context) {
        let region = MKCoordinateRegion(
            center: coordinate,
            span: MKCoordinateSpan(latitudeDelta: 0.05, longitudeDelta: 0.05)
        )
        uiView.setRegion(region, animated: true)
    }
}
```

### Embed SwiftUI in UIKit
```swift
let swiftUIView = MySwiftUIView()
let hostingController = UIHostingController(rootView: swiftUIView)
addChild(hostingController)
view.addSubview(hostingController.view)
hostingController.didMove(toParent: self)
```

## Common Mistakes

### 1. Heavy Body
```swift
// BAD
var body: some View {
    let filtered = items.filter { $0.isActive }  // Runs on every re-render
    let sorted = filtered.sorted(by: { $0.date > $1.date })
    List(sorted) { ... }
}

// GOOD: Compute in model or use computed property
var activeItems: [Item] {
    items.filter(\.isActive).sorted(by: { $0.date > $1.date })
}
```

### 2. AnyView
```swift
// BAD: Destroys diffing performance
func content() -> AnyView {
    if showDetail {
        return AnyView(DetailView())
    }
    return AnyView(ListView())
}

// GOOD: Use @ViewBuilder
@ViewBuilder
func content() -> some View {
    if showDetail {
        DetailView()
    } else {
        ListView()
    }
}
```

### 3. Missing IDs in ForEach
```swift
// BAD: No stable identity
ForEach(0..<items.count, id: \.self) { index in ... }

// GOOD: Use Identifiable conformance
ForEach(items) { item in ... }  // Item: Identifiable
```
