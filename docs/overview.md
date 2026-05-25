# iOS SwiftUI Architecture Overview

## Philosophy

This project follows a **scope-based MVVM architecture** built on SwiftUI and Swift Concurrency. Every feature is self-contained with its own Model, View, ViewModel, and Repository — making features easy to add, modify, or remove without touching unrelated code. Shared infrastructure (networking, extensions, components, theme) lives in `Core/` and `Network/`, while each feature scope is fully isolated.

The architecture is designed around four principles:

1. **Reuse over duplication** — shared components, extensions, utilities, and theme tokens are defined once and consumed everywhere.
2. **Scope isolation** — each feature owns its data model, UI, business logic, and data-access layer. Features never reach into each other's internals.
3. **Preview-driven development** — every SwiftUI view must be previewable with zero setup. Models and ViewModels provide stubs/mocks for `#Preview`.
4. **Extension-heavy** — custom ViewModifiers, Foundation type extensions, and entity stubs keep code concise, readable, and DRY.

**Target:** iOS 17+ · SwiftUI · Swift Concurrency (async/await) · `@Observable` macro

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────┐
│                  SwiftUI View                    │
│       (Screen owns ViewModel via @State)        │
│       (View is pure UI — receives data)         │
└────────────────────┬────────────────────────────┘
                     │ observes @Observable properties
                     │
┌────────────────────▼────────────────────────────┐
│                 ViewModel                        │
│    @Observable class, async/await methods        │
│    Receives Repository via init (protocol)       │
└────────────────────┬────────────────────────────┘
                     │ calls protocol methods (async)
                     │
┌────────────────────▼────────────────────────────┐
│              Repository (Protocol)               │
│          RepositoryImpl (Concrete)               │
│     Maps network responses to domain models      │
└────────────────────┬────────────────────────────┘
                     │ async/await
                     │
┌────────────────────▼────────────────────────────┐
│              NetworkService                       │
│     URLSession + Endpoint enum + Decodable        │
│     Generic request<T: Decodable> method          │
└─────────────────────────────────────────────────┘
```

**Data flows down.** User actions flow up from View → ViewModel → Repository → Network. State changes propagate down automatically via `@Observable`.

**Ownership:**
- View **owns** ViewModel (via `@State`)
- ViewModel **depends on** Repository (via protocol in init)
- Repository **depends on** NetworkService (via protocol in init)
- NetworkService **owns** URLSession configuration

---

## Project Structure

```
ProjectName/
├── App/
│   ├── ProjectNameApp.swift              # @main entry, Environment setup
│   ├── AppState.swift                    # @Observable shared app state
│   ├── Launch/
│   │   └── SplashScreen.swift            # Launch/splash animation screen
│   └── DI/
│       └── DependencyContainer.swift     # Service registration & resolution
│
├── Network/                              # Top-level — HTTP layer
│   ├── NetworkService.swift              # Protocol + URLSession async/await impl
│   ├── Endpoint.swift                    # Enum-based endpoint definition
│   ├── HTTPMethod.swift                  # GET, POST, PUT, DELETE
│   └── NetworkError.swift                # Network-specific error types
│
├── Core/
│   ├── Storage/
│   │   ├── SessionService.swift          # UserDefaults wrapper for session data
│   │   └── KeychainService.swift         # Keychain wrapper for tokens/secrets
│   ├── Extensions/
│   │   ├── ViewModifiers.swift           # Custom ViewModifiers
│   │   ├── DateFormatting.swift          # Date formatting helpers
│   │   ├── StringValidation.swift        # Email, empty, length validation
│   │   ├── ColorTheme.swift              # Semantic color accessors
│   │   └── URLRequestBuilder.swift       # Request configuration helpers
│   ├── Components/
│   │   ├── AppButton.swift               # Reusable button with variants
│   │   ├── AppTextField.swift            # Reusable text field
│   │   ├── LoadingView.swift             # Standard loading indicator
│   │   └── ErrorView.swift               # Standard error display
│   ├── Theme/
│   │   ├── AppTheme.swift                # Semantic colors, fonts, config
│   │   ├── AppSpacing.swift              # Spacing constants
│   │   └── AppRadius.swift              # Corner radius constants
│   ├── Utils/
│   │   ├── AppError.swift                # App-wide error enum
│   │   └── ResultExtensions.swift        # Result type helpers
│   └── Constants/
│       ├── AppConstants.swift            # App-wide constants (pagination, timeouts)
│       ├── ApiEndpoints.swift            # All API path constants
│       ├── AppConfig.swift               # Environment config (dev/staging/prod)
│       └── AppStrings.swift              # Shared localized string keys
│
├── Features/
│   └── {Feature}/                        # e.g., Product, Auth, Profile
│       ├── Model/
│       │   ├── {Feature}Model.swift          # Codable + Identifiable + Hashable
│       │   └── {Feature}ModelStub.swift      # #if DEBUG — static var stub
│       ├── View/
│       │   ├── {Feature}Screen.swift         # Owns ViewModel via @State
│       │   ├── {Feature}View.swift           # Pure UI — receives data
│       │   └── {Feature}Row.swift            # Feature-specific components (flat, no subfolder)
│       ├── ViewModel/
│       │   ├── {Feature}ViewModel.swift      # @Observable, async methods
│       │   └── {Feature}ViewModelStub.swift  # #if DEBUG — mock factory
│       └── Repository/
│           ├── {Feature}Repository.swift     # Protocol (abstract interface)
│           └── {Feature}RepositoryImpl.swift # Concrete implementation
│
├── Shared/
│   ├── Models/
│   │   └── PaginationModel.swift         # Shared pagination response model
│   ├── Views/
│   │   └── EmptyStateView.swift          # Cross-feature empty state
│   └── Modifiers/
│       └── ShimmerModifier.swift          # Loading shimmer effect
│
├── Navigation/
│   ├── AppRouter.swift                   # NavigationStack + path management
│   ├── Route.swift                       # Enum of all routes (Hashable)
│   ├── MainTabView.swift                 # TabView with per-tab NavigationStack
│   └── DeepLinkHandler.swift             # URL → Route conversion
│
└── Resources/
    ├── Assets.xcassets                   # Images, colors, app icon
    └── Localizable.xcstrings             # Localization strings
```

### Why This Structure?

| Concern | Location | Rationale |
|---------|----------|-----------|
| App bootstrap & DI | `App/` | Single entry point for environment and dependency setup |
| Splash / launch screen | `App/Launch/` | Animated splash before main content loads |
| HTTP networking | `Network/` | Isolated network layer — independent of features |
| Session & secure storage | `Core/Storage/` | Protocol-wrapped storage for testability |
| Extension methods | `Core/Extensions/` | Cross-cutting helpers available everywhere |
| Atomic UI primitives | `Core/Components/` | Buttons, inputs, loading — used by any feature |
| Visual styling | `Core/Theme/` | Single source of truth for colors, spacing, fonts |
| Pure helpers | `Core/Utils/` | Error types, Result extensions — no UI dependency |
| Environment config | `Core/Constants/` | Dev/staging/prod base URLs and feature flags |
| Constants | `Core/Constants/` | All magic values centralized |
| Feature code | `Features/{Name}/` | Isolated scope: Model, View, ViewModel, Repository |
| Cross-feature views | `Shared/Views/` | Composed views used across 2+ features |
| Routing | `Navigation/` | All routes and deep link handling in one place |

---

## Scope-Based Feature Architecture

Every feature is a self-contained scope with four layers:

```
Features/Product/
├── Model/
│   ├── ProductModel.swift            # Codable + Identifiable + Hashable
│   └── ProductModelStub.swift        # #if DEBUG — preview data
├── View/
│   ├── ProductScreen.swift           # Owns ViewModel, provides to subviews
│   ├── ProductListView.swift         # Pure UI — renders product list
│   └── ProductRow.swift              # Row component for list (flat, no subfolder)
├── ViewModel/
│   ├── ProductViewModel.swift        # @Observable @MainActor, fetches & manages state
│   └── ProductViewModelStub.swift    # #if DEBUG — mock factory for previews
└── Repository/
    ├── ProductRepository.swift       # Protocol: what operations exist
    └── ProductRepositoryImpl.swift   # URLSession-backed implementation
```

### Layer Responsibilities

| Layer | Responsibility | Imports |
|-------|---------------|---------|
| **Model** | Data shape. Codable + Identifiable + Hashable. No logic. | `Foundation` only |
| **Repository** | Data access. Fetches from network, maps to Model. | `Foundation`, `Network` |
| **ViewModel** | Business logic. Calls repository, manages state. | `Foundation`, Model, Repository protocol. `@MainActor` |
| **View** | UI rendering. Observes ViewModel, dispatches actions. | `SwiftUI`, Model, ViewModel |

### Adding a New Feature

1. Create folder: `Features/{FeatureName}/`
2. Add four sub-folders: `Model/`, `View/`, `ViewModel/`, `Repository/`
3. Define model in `Model/` — conforming to `Codable` + `Identifiable` + `Hashable`
4. Create `ModelStub.swift` with `static var stub` and `static var stubs`
5. Define repository protocol + implementation in `Repository/`
6. Create ViewModel (`@Observable`) with async methods in `ViewModel/`
7. Create `ViewModelStub.swift` with `static func mock()` factory
8. Build Screen (owns ViewModel) + View (pure UI) in `View/`
9. Add `#Preview` to every view file using stub data
10. Register route in `Navigation/Route.swift`
11. Wire dependencies in `App/DI/DependencyContainer.swift`

No other feature needs to be modified.

---

## Data Flow Through a Feature

```
User taps "Refresh"
        │
        ▼
  ProductScreen (View/)
  @State var viewModel = ProductViewModel(repository: ...)
  Body calls: .task { await viewModel.fetchProducts() }
        │
        ▼
  ProductViewModel (@Observable @MainActor)
  func fetchProducts() async {
      isLoading = true
      let result = await repository.getProducts()
      // handle result...
      isLoading = false
  }
        │
        ▼
  ProductRepositoryImpl (Repository/)
  func getProducts() async -> Result<[ProductModel], AppError> {
      return await networkService.request(endpoint: .products)
  }
        │
        ▼
  NetworkService (Network/)
  URLSession.shared.data(for: request)
  → Decodes JSON → Returns [ProductModel]
        │
        ▼
  ProductViewModel
  self.products = decodedProducts   // @Observable triggers view update
        │
        ▼
  ProductScreen / ProductListView
  Automatically re-renders — @Observable detected property change
```

---

## App Root Structure

The app follows a launch flow: **Splash → Auth Check → Main App (TabView) or Login**.

### Launch Flow

```
App Launch
    │
    ▼
SplashScreen (App/Launch/)
    │ checks auth state
    ▼
┌─────────────────────────────────────┐
│ isAuthenticated?                     │
├──── YES ─────────┬──── NO ──────────┤
│                  │                   │
▼                  │                   ▼
MainTabView        │              LoginScreen
(TabView with      │              (Auth feature)
 NavigationStack   │
 per tab)          │
└──────────────────┴───────────────────┘
```

### SplashScreen

```swift
// App/Launch/SplashScreen.swift
import SwiftUI

struct SplashScreen: View {
    @Environment(AppState.self) private var appState
    @State private var isActive = false
    
    var body: some View {
        Group {
            if isActive {
                if appState.isAuthenticated {
                    MainTabView()
                } else {
                    LoginScreen()
                }
            } else {
                splashContent
            }
        }
        .task {
            // Perform startup work: check token validity, load cached data
            try? await Task.sleep(for: .seconds(1.5))
            withAnimation { isActive = true }
        }
    }
    
    private var splashContent: some View {
        VStack(spacing: AppSpacing.lg) {
            Image(systemName: "app.fill")
                .font(.system(size: 80))
                .foregroundStyle(.accent)
            Text(AppConstants.appName)
                .font(.title)
                .fontWeight(.bold)
        }
    }
}

#Preview {
    SplashScreen()
        .environment(AppState())
}
```

### MainTabView

```swift
// App/MainTabView.swift (or Navigation/MainTabView.swift)
import SwiftUI

struct MainTabView: View {
    @State private var selectedTab = 0
    
    var body: some View {
        TabView(selection: $selectedTab) {
            Tab("Home", systemImage: "house", value: 0) {
                NavigationStack {
                    HomeScreen()
                }
            }
            
            Tab("Search", systemImage: "magnifyingglass", value: 1) {
                NavigationStack {
                    SearchScreen()
                }
            }
            
            Tab("Profile", systemImage: "person", value: 2) {
                NavigationStack {
                    ProfileScreen()
                }
            }
        }
    }
}

#Preview {
    MainTabView()
        .environment(DependencyContainer())
        .environment(AppState())
}
```

### Rules

- Each tab has its own `NavigationStack` — navigation state is independent per tab
- `SplashScreen` handles the auth gate — determines initial route
- Splash can perform startup tasks: validate token, pre-fetch data, check app version
- Use `TabView` with `Tab` (iOS 18+) or `tabItem` (iOS 17) for bottom navigation
- `AppState.isAuthenticated` drives the root-level conditional rendering

---

## Environment Configuration

```swift
// Core/Constants/AppConfig.swift
import Foundation

enum Environment {
    case development
    case staging
    case production
}

enum AppConfig {
    static var current: Environment {
        #if DEBUG
        return .development
        #else
        return .production
        #endif
    }
    
    static var baseURL: String {
        switch current {
        case .development:  return "https://dev-api.example.com"
        case .staging:      return "https://staging-api.example.com"
        case .production:   return "https://api.example.com"
        }
    }
    
    static var isDebug: Bool { current == .development }
}
```

Use `AppConfig.baseURL` in `ApiEndpoints` and `Endpoint.urlRequest` instead of hard-coded hosts.

---

## State Management

### Property Wrappers & Macros

| Wrapper / Macro | Scope | When to Use | Example |
|-----------------|-------|-------------|---------|
| `@State` | View-local | Simple value types (toggles, text, sheet state) | `@State private var isPresented = false` |
| `@Observable` | ViewModel | Class that holds feature state, observed by View | `@Observable class ProductViewModel { }` |
| `@State` (with `@Observable`) | View owns ViewModel | Screen-level ViewModel ownership | `@State private var viewModel = ProductViewModel()` |
| `@Environment` | Injected from parent | Shared state, DI dependencies, system values | `@Environment(AppState.self) var appState` |
| `@Binding` | Child ↔ Parent | Two-way communication with parent view | `@Binding var selectedTab: Int` |
| `@Bindable` | With `@Observable` | Create bindings to @Observable properties | `@Bindable var viewModel: ProductViewModel` |

### @Observable — Primary Pattern (iOS 17+)

The `@Observable` macro automatically tracks property access and triggers view updates. No need for `@Published` or manual `objectWillChange`.

```swift
@Observable @MainActor
class ProductViewModel {
    // All stored properties are automatically observed
    var products: [ProductModel] = []
    var isLoading = false
    var errorMessage: String?
    
    private let repository: ProductRepository
    
    init(repository: ProductRepository) {
        self.repository = repository
    }
    
    func fetchProducts() async {
        isLoading = true
        defer { isLoading = false }
        
        let result = await repository.getProducts()
        switch result {
        case .success(let data):
            products = data
        case .failure(let error):
            errorMessage = error.userMessage
        }
    }
}
```

**View usage:**

```swift
struct ProductScreen: View {
    @State private var viewModel = ProductViewModel(
        repository: ProductRepositoryImpl(networkService: NetworkServiceImpl())
    )
    
    var body: some View {
        ProductListView(viewModel: viewModel)
            .task { await viewModel.fetchProducts() }
    }
}

struct ProductListView: View {
    let viewModel: ProductViewModel  // Just a let — @Observable handles updates
    
    var body: some View {
        List(viewModel.products) { product in
            ProductRow(product: product)
        }
        .overlay {
            if viewModel.isLoading { LoadingView() }
        }
    }
}
```

### ObservableObject Fallback (pre-iOS 17)

For projects needing iOS 16/15 support, use the older pattern:

| Old (ObservableObject) | New (@Observable) | Notes |
|------------------------|-------------------|-------|
| `class VM: ObservableObject` | `@Observable class VM` | Macro replaces protocol |
| `@Published var x` | `var x` | All properties auto-observed |
| `@StateObject var vm` | `@State var vm` | View owns the instance |
| `@ObservedObject var vm` | `let vm` (or param) | View receives instance |
| `@EnvironmentObject var x` | `@Environment(X.self) var x` | Type-based lookup |

```swift
// OLD — ObservableObject
class ProductViewModel: ObservableObject {
    @Published var products: [ProductModel] = []
    @Published var isLoading = false
}

struct ProductScreen: View {
    @StateObject private var viewModel = ProductViewModel()
    // ...
}

// NEW — @Observable (preferred)
@Observable @MainActor
class ProductViewModel {
    var products: [ProductModel] = []
    var isLoading = false
}

struct ProductScreen: View {
    @State private var viewModel = ProductViewModel()
    // ...
}
```

---

## Stub & Preview Pattern

> **This is the most critical convention.** Every SwiftUI view must be instantly previewable in Xcode Canvas with zero manual setup.

The pattern: **ModelStub → ViewModelStub → #Preview**

### Model Stub

Every model gets a companion stub file providing static preview data:

```swift
// Features/Product/Model/ProductModelStub.swift
#if DEBUG
extension ProductModel {
    static var stub: ProductModel {
        ProductModel(
            id: "prod-001",
            name: "Wireless Headphones",
            description: "Premium noise-cancelling headphones",
            price: 299.99,
            imageURL: URL(string: "https://example.com/headphones.jpg"),
            category: "Electronics",
            isAvailable: true
        )
    }
    
    static var stubs: [ProductModel] {
        [
            .stub,
            ProductModel(
                id: "prod-002",
                name: "Smart Watch",
                description: "Fitness tracking smartwatch",
                price: 199.99,
                imageURL: URL(string: "https://example.com/watch.jpg"),
                category: "Electronics",
                isAvailable: true
            ),
            ProductModel(
                id: "prod-003",
                name: "Laptop Stand",
                description: "Ergonomic aluminum stand",
                price: 79.99,
                imageURL: nil,
                category: "Accessories",
                isAvailable: false
            ),
        ]
    }
}
#endif
```

### ViewModel Stub

Every ViewModel gets a mock factory that returns a pre-configured instance:

```swift
// Features/Product/ViewModel/ProductViewModelStub.swift
#if DEBUG
extension ProductViewModel {
    static func mock(
        products: [ProductModel] = ProductModel.stubs,
        isLoading: Bool = false,
        errorMessage: String? = nil
    ) -> ProductViewModel {
        let viewModel = ProductViewModel(repository: MockProductRepository())
        viewModel.products = products
        viewModel.isLoading = isLoading
        viewModel.errorMessage = errorMessage
        return viewModel
    }
}

// Mock repository for previews — returns stub data without network
private class MockProductRepository: ProductRepository {
    func getProducts() async -> Result<[ProductModel], AppError> {
        .success(ProductModel.stubs)
    }
    
    func getProduct(id: String) async -> Result<ProductModel, AppError> {
        .success(.stub)
    }
}
#endif
```

### Preview Usage

Every View/Screen file must include `#Preview` using stubs:

```swift
// Features/Product/View/ProductScreen.swift
struct ProductScreen: View {
    @State private var viewModel: ProductViewModel
    
    init(viewModel: ProductViewModel = ProductViewModel(repository: ProductRepositoryImpl())) {
        _viewModel = State(initialValue: viewModel)
    }
    
    var body: some View {
        ProductListView(viewModel: viewModel)
            .task { await viewModel.fetchProducts() }
    }
}

#Preview {
    ProductScreen(viewModel: .mock())
}

#Preview("Loading State") {
    ProductScreen(viewModel: .mock(isLoading: true))
}

#Preview("Error State") {
    ProductScreen(viewModel: .mock(products: [], errorMessage: "Network unavailable"))
}

#Preview("Empty State") {
    ProductScreen(viewModel: .mock(products: []))
}
```

### Rules

1. Every `{Feature}Model.swift` **must** have a companion `{Feature}ModelStub.swift`
2. Every `{Feature}ViewModel.swift` **must** have a companion `{Feature}ViewModelStub.swift`
3. Every View/Screen file **must** include at least one `#Preview` using stub data
4. Stubs are wrapped in `#if DEBUG` — excluded from release builds
5. Mock repositories in stub files return stub data synchronously (no actual network)
6. Multiple `#Preview` blocks are encouraged for different states (loading, error, empty, populated)

---

## Networking Layer

### NetworkService Protocol

```swift
// Network/NetworkService.swift
protocol NetworkService {
    func request<T: Decodable>(endpoint: Endpoint) async -> Result<T, AppError>
    func request(endpoint: Endpoint) async -> Result<Void, AppError>
}
```

### URLSession Implementation

```swift
final class NetworkServiceImpl: NetworkService {
    private let session: URLSession
    private let decoder: JSONDecoder
    private let sessionService: SessionService
    
    init(
        session: URLSession = .shared,
        decoder: JSONDecoder = .appDefault,
        sessionService: SessionService = SessionServiceImpl()
    ) {
        self.session = session
        self.decoder = decoder
        self.sessionService = sessionService
    }
    
    func request<T: Decodable>(endpoint: Endpoint) async -> Result<T, AppError> {
        do {
            var request = endpoint.urlRequest
            
            // Attach auth token if available
            if let token = sessionService.accessToken {
                request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
            }
            
            let (data, response) = try await session.data(for: request)
            
            guard let httpResponse = response as? HTTPURLResponse else {
                return .failure(.network(.invalidResponse))
            }
            
            switch httpResponse.statusCode {
            case 200...299:
                let decoded = try decoder.decode(T.self, from: data)
                return .success(decoded)
            case 401:
                return .failure(.unauthorized)
            case 400...499:
                return .failure(.server(statusCode: httpResponse.statusCode, message: nil))
            case 500...599:
                return .failure(.server(statusCode: httpResponse.statusCode, message: nil))
            default:
                return .failure(.unknown)
            }
        } catch let error as DecodingError {
            return .failure(.decoding(error.localizedDescription))
        } catch let error as URLError {
            return .failure(.network(.from(error)))
        } catch {
            return .failure(.unknown)
        }
    }
}
```

### Endpoint Enum

```swift
// Network/Endpoint.swift
enum Endpoint {
    case products
    case productDetail(id: String)
    case createProduct(body: Encodable)
    case login(email: String, password: String)
    
    var path: String {
        switch self {
        case .products:                     return "/products"
        case .productDetail(let id):        return "/products/\(id)"
        case .createProduct:                return "/products"
        case .login:                        return "/auth/login"
        }
    }
    
    var method: HTTPMethod {
        switch self {
        case .products, .productDetail:     return .get
        case .createProduct, .login:        return .post
        }
    }
    
    var body: Encodable? {
        switch self {
        case .createProduct(let body):      return body
        case .login(let email, let pass):   return LoginRequest(email: email, password: pass)
        default:                            return nil
        }
    }
    
    var urlRequest: URLRequest {
        var components = URLComponents()
        components.scheme = "https"
        components.host = AppConstants.apiBaseURL
        components.path = path
        
        var request = URLRequest(url: components.url!)
        request.httpMethod = method.rawValue
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        
        if let body {
            request.httpBody = try? JSONEncoder().encode(body)
        }
        
        return request
    }
}
```

### HTTPMethod

```swift
// Network/HTTPMethod.swift
enum HTTPMethod: String {
    case get = "GET"
    case post = "POST"
    case put = "PUT"
    case patch = "PATCH"
    case delete = "DELETE"
}
```

---

## Repository Pattern

Repositories provide the **data-access abstraction** between ViewModels and the network layer.

### Protocol (Abstract Interface)

```swift
// Features/Product/Repository/ProductRepository.swift
protocol ProductRepository {
    func getProducts() async -> Result<[ProductModel], AppError>
    func getProduct(id: String) async -> Result<ProductModel, AppError>
    func createProduct(_ product: ProductModel) async -> Result<ProductModel, AppError>
    func deleteProduct(id: String) async -> Result<Void, AppError>
}
```

### Implementation (Concrete)

```swift
// Features/Product/Repository/ProductRepositoryImpl.swift
final class ProductRepositoryImpl: ProductRepository {
    private let networkService: NetworkService
    
    init(networkService: NetworkService = NetworkServiceImpl()) {
        self.networkService = networkService
    }
    
    func getProducts() async -> Result<[ProductModel], AppError> {
        await networkService.request(endpoint: .products)
    }
    
    func getProduct(id: String) async -> Result<ProductModel, AppError> {
        await networkService.request(endpoint: .productDetail(id: id))
    }
    
    func createProduct(_ product: ProductModel) async -> Result<ProductModel, AppError> {
        await networkService.request(endpoint: .createProduct(body: product))
    }
    
    func deleteProduct(id: String) async -> Result<Void, AppError> {
        await networkService.request(endpoint: .deleteProduct(id: id))
    }
}
```

### Rules

- One repository per feature scope
- Protocol defines **what** operations exist — no implementation details
- Implementation handles **how** — network calls, mapping, error conversion
- ViewModel depends on the **protocol**, never the concrete class
- This enables mock injection for previews and tests

---

## Extension Philosophy

Extensions keep code concise by adding computed properties and methods to existing types. Follow the naming convention: `TypePurpose.swift` for Core extensions, `TypeStub.swift` for feature stubs.

### View Modifiers — `Core/Extensions/ViewModifiers.swift`

```swift
extension View {
    /// Applies a loading overlay when condition is true
    func loadingOverlay(_ isLoading: Bool) -> some View {
        overlay {
            if isLoading {
                ZStack {
                    Color.black.opacity(0.3)
                    ProgressView()
                        .tint(.white)
                }
                .ignoresSafeArea()
            }
        }
    }
    
    /// Conditionally applies a modifier
    @ViewBuilder
    func `if`<Content: View>(_ condition: Bool, transform: (Self) -> Content) -> some View {
        if condition {
            transform(self)
        } else {
            self
        }
    }
    
    /// Standard card styling
    func cardStyle() -> some View {
        self
            .padding(AppSpacing.md)
            .background(Color(.systemBackground))
            .clipShape(RoundedRectangle(cornerRadius: AppRadius.md))
            .shadow(color: .black.opacity(0.05), radius: 4, y: 2)
    }
    
    /// Hide keyboard
    func hideKeyboard() {
        UIApplication.shared.sendAction(#selector(UIResponder.resignFirstResponder), to: nil, from: nil, for: nil)
    }
}
```

### Date Formatting — `Core/Extensions/DateFormatting.swift`

```swift
extension Date {
    var formatted_ddMMMMyyyy: String {
        self.formatted(.dateTime.day().month(.wide).year())
    }
    
    var timeAgo: String {
        let formatter = RelativeDateTimeFormatter()
        formatter.unitsStyle = .short
        return formatter.localizedString(for: self, relativeTo: .now)
    }
    
    var isToday: Bool {
        Calendar.current.isDateInToday(self)
    }
}
```

### String Validation — `Core/Extensions/StringValidation.swift`

```swift
extension String {
    var isValidEmail: Bool {
        let pattern = #"^[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"#
        return self.range(of: pattern, options: .regularExpression) != nil
    }
    
    var isNotEmpty: Bool { !isEmpty }
    
    var trimmed: String {
        trimmingCharacters(in: .whitespacesAndNewlines)
    }
}
```

### Naming Convention

| Type | Location | File Name |
|------|----------|-----------|
| SwiftUI View extensions | `Core/Extensions/` | `ViewModifiers.swift` |
| Foundation type extensions | `Core/Extensions/` | `DateFormatting.swift`, `StringValidation.swift` |
| Model stubs | `Features/{Feature}/Model/` | `{Feature}ModelStub.swift` |
| ViewModel stubs | `Features/{Feature}/ViewModel/` | `{Feature}ViewModelStub.swift` |

---

## Navigation

### Route Enum

All app routes defined as a `Hashable` enum with associated values for parameters:

```swift
// Navigation/Route.swift
enum Route: Hashable {
    case productList
    case productDetail(id: String)
    case profile
    case settings
    case login
}
```

### AppRouter

Manages navigation state with `NavigationStack` and `NavigationPath`:

```swift
// Navigation/AppRouter.swift
@Observable
class AppRouter {
    var path = NavigationPath()
    
    func navigate(to route: Route) {
        path.append(route)
    }
    
    func pop() {
        guard !path.isEmpty else { return }
        path.removeLast()
    }
    
    func popToRoot() {
        path = NavigationPath()
    }
}
```

### Usage in App Root

```swift
struct ContentView: View {
    @State private var router = AppRouter()
    
    var body: some View {
        NavigationStack(path: $router.path) {
            HomeView()
                .navigationDestination(for: Route.self) { route in
                    switch route {
                    case .productList:
                        ProductScreen()
                    case .productDetail(let id):
                        ProductDetailScreen(productId: id)
                    case .profile:
                        ProfileScreen()
                    case .settings:
                        SettingsScreen()
                    case .login:
                        LoginScreen()
                    }
                }
        }
        .environment(router)
    }
}
```

### Deep Linking

```swift
// Navigation/DeepLinkHandler.swift
struct DeepLinkHandler {
    static func route(from url: URL) -> Route? {
        guard let components = URLComponents(url: url, resolvingAgainstBaseURL: true) else {
            return nil
        }
        
        let pathComponents = components.path.split(separator: "/")
        
        switch pathComponents.first {
        case "product":
            if let id = pathComponents.dropFirst().first.map(String.init) {
                return .productDetail(id: id)
            }
            return .productList
        case "profile":
            return .profile
        default:
            return nil
        }
    }
}
```

---

## Error Handling

### AppError Enum

```swift
// Core/Utils/AppError.swift
enum AppError: Error, Equatable {
    case network(NetworkErrorReason)
    case decoding(String)
    case unauthorized
    case server(statusCode: Int, message: String?)
    case validation(String)
    case unknown
    
    var userMessage: String {
        switch self {
        case .network(let reason):
            return reason.userMessage
        case .decoding:
            return "Unable to process server response."
        case .unauthorized:
            return "Session expired. Please log in again."
        case .server(_, let message):
            return message ?? "Something went wrong. Please try again."
        case .validation(let message):
            return message
        case .unknown:
            return "An unexpected error occurred."
        }
    }
}

enum NetworkErrorReason: Equatable {
    case noConnection
    case timeout
    case invalidResponse
    
    var userMessage: String {
        switch self {
        case .noConnection:     return "No internet connection."
        case .timeout:          return "Request timed out. Please try again."
        case .invalidResponse:  return "Invalid server response."
        }
    }
    
    static func from(_ urlError: URLError) -> NetworkErrorReason {
        switch urlError.code {
        case .notConnectedToInternet, .networkConnectionLost:
            return .noConnection
        case .timedOut:
            return .timeout
        default:
            return .invalidResponse
        }
    }
}
```

### Error Flow

```
NetworkService catches URLError/DecodingError
        → converts to AppError
        → returns Result<T, AppError>

Repository passes Result through (or transforms)
        → returns Result<T, AppError>

ViewModel switches on Result
        → .success: updates state properties
        → .failure: sets errorMessage

View displays error
        → .alert(isPresented:) or ErrorView component
```

### Rules

- No silent failures — every error path must surface to the user or be logged
- Repositories return `Result<T, AppError>` — never throw
- ViewModels catch errors and expose them as observable properties
- Views display errors using `.alert` modifier or `ErrorView` component
- Network errors are user-facing messages — no raw error dumps

---

## Persistence

### SessionService — UserDefaults Wrapper

```swift
// Core/Storage/SessionService.swift
protocol SessionService {
    var accessToken: String? { get set }
    var isAuthenticated: Bool { get }
    var userId: String? { get set }
    func clearSession()
}

final class SessionServiceImpl: SessionService {
    private let defaults: UserDefaults
    
    init(defaults: UserDefaults = .standard) {
        self.defaults = defaults
    }
    
    var accessToken: String? {
        get { defaults.string(forKey: Keys.accessToken) }
        set { defaults.set(newValue, forKey: Keys.accessToken) }
    }
    
    var isAuthenticated: Bool { accessToken != nil }
    
    var userId: String? {
        get { defaults.string(forKey: Keys.userId) }
        set { defaults.set(newValue, forKey: Keys.userId) }
    }
    
    func clearSession() {
        defaults.removeObject(forKey: Keys.accessToken)
        defaults.removeObject(forKey: Keys.userId)
    }
    
    private enum Keys {
        static let accessToken = "session.accessToken"
        static let userId = "session.userId"
    }
}
```

### KeychainService — Secure Token Storage

For sensitive data (refresh tokens, API keys), use Keychain via a protocol wrapper.

### SwiftData — Structured Local Data (iOS 17+)

For features requiring offline support or complex local data (favorites, drafts, cache), use SwiftData with `@Model` classes. Keep SwiftData models separate from network models — map between them in the repository layer.

---

## Dependency Injection

### DependencyContainer

```swift
// App/DI/DependencyContainer.swift
@Observable
class DependencyContainer {
    // Core Services
    let networkService: NetworkService
    let sessionService: SessionService
    
    // Repositories (lazy — created when first accessed)
    lazy var productRepository: ProductRepository = ProductRepositoryImpl(
        networkService: networkService
    )
    lazy var authRepository: AuthRepository = AuthRepositoryImpl(
        networkService: networkService,
        sessionService: sessionService
    )
    
    init(
        networkService: NetworkService = NetworkServiceImpl(),
        sessionService: SessionService = SessionServiceImpl()
    ) {
        self.networkService = networkService
        self.sessionService = sessionService
    }
}
```

### App-Level Wiring

```swift
// App/ProjectNameApp.swift
@main
struct ProjectNameApp: App {
    @State private var container = DependencyContainer()
    @State private var appState = AppState()
    @State private var router = AppRouter()
    
    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(container)
                .environment(appState)
                .environment(router)
        }
    }
}
```

### View Access to Dependencies

```swift
struct ProductScreen: View {
    @Environment(DependencyContainer.self) private var container
    @State private var viewModel: ProductViewModel?
    
    var body: some View {
        Group {
            if let viewModel {
                ProductListView(viewModel: viewModel)
            }
        }
        .task {
            if viewModel == nil {
                viewModel = ProductViewModel(repository: container.productRepository)
                await viewModel?.fetchProducts()
            }
        }
    }
}
```

### Scope Table

| Scope | Mechanism | Lifecycle | Example |
|-------|-----------|-----------|---------|
| App-wide services | `DependencyContainer` via `.environment()` | App lifetime | NetworkService, SessionService |
| App-wide state | `AppState` via `.environment()` | App lifetime | Auth status, user profile |
| Navigation | `AppRouter` via `.environment()` | App lifetime | Navigation path |
| Feature ViewModel | `@State` in Screen | Screen lifetime | ProductViewModel |
| Local view state | `@State` in View | View lifetime | `isPresented`, `searchText` |

---

## Testing

### Swift Testing Framework (Xcode 16+)

```swift
import Testing
@testable import ProjectName

@Suite("ProductViewModel Tests")
struct ProductViewModelTests {
    
    @Test("Fetches products successfully")
    func fetchProducts_success() async {
        // Arrange
        let mockRepo = MockProductRepository(
            result: .success(ProductModel.stubs)
        )
        let viewModel = ProductViewModel(repository: mockRepo)
        
        // Act
        await viewModel.fetchProducts()
        
        // Assert
        #expect(viewModel.products.count == 3)
        #expect(viewModel.isLoading == false)
        #expect(viewModel.errorMessage == nil)
    }
    
    @Test("Handles network error")
    func fetchProducts_networkError() async {
        let mockRepo = MockProductRepository(
            result: .failure(.network(.noConnection))
        )
        let viewModel = ProductViewModel(repository: mockRepo)
        
        await viewModel.fetchProducts()
        
        #expect(viewModel.products.isEmpty)
        #expect(viewModel.errorMessage == "No internet connection.")
    }
}

// Mock Repository for tests
struct MockProductRepository: ProductRepository {
    let result: Result<[ProductModel], AppError>
    
    func getProducts() async -> Result<[ProductModel], AppError> { result }
    func getProduct(id: String) async -> Result<ProductModel, AppError> { .success(.stub) }
    func createProduct(_ product: ProductModel) async -> Result<ProductModel, AppError> { .success(.stub) }
    func deleteProduct(id: String) async -> Result<Void, AppError> { .success(()) }
}
```

### Testing Strategy

| Layer | What to Test | How |
|-------|-------------|-----|
| **ViewModel** | State changes after async calls | Inject mock repository, call method, assert properties |
| **Repository** | Response mapping, error conversion | Inject mock NetworkService, verify decoding |
| **NetworkService** | Request construction, response handling | Use `URLProtocol` mock or protocol-based mock |
| **Views** | UI state rendering, interactions | Preview-based visual testing + UI tests for critical flows |

### Rules

- Every ViewModel must have corresponding tests
- Mock dependencies via protocol conformance — no mocking frameworks needed
- Use `ProductModel.stub` / `.stubs` in tests — same stubs as previews
- Test both success and failure paths
- Async tests use `async` test functions directly — no callbacks

---

## Reusability Strategy

### Core Components — `Core/Components/`

Atomic, configurable UI primitives used throughout the app:

| Component | Purpose |
|-----------|---------|
| `AppButton` | Primary, secondary, destructive variants with loading state |
| `AppTextField` | Labeled input with validation error display |
| `LoadingView` | Consistent loading indicator (ProgressView wrapper) |
| `ErrorView` | Standard error display with retry action |

**Rule:** Before creating a view inside a feature's `View/`, check if `Core/Components/` already solves the need. If a feature component is used in 2+ features, promote it to `Shared/Views/`.

### Shared Views — `Shared/Views/`

Composed views combining multiple core components for cross-feature use:

| View | Purpose |
|------|---------|
| `EmptyStateView` | No-content state with icon, message, and action |
| `PaginatedListView` | Infinite scroll list with loading footer |

### Theme — `Core/Theme/`

Single source of truth for all visual styling:

```swift
// Core/Theme/AppSpacing.swift
enum AppSpacing {
    static let xxs: CGFloat = 2
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
    static let xl: CGFloat = 32
    static let xxl: CGFloat = 48
}

// Core/Theme/AppRadius.swift
enum AppRadius {
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 12
    static let lg: CGFloat = 16
    static let xl: CGFloat = 24
    static let full: CGFloat = .infinity  // Capsule
}
```

**Rule:** No hard-coded spacing, colors, or font sizes anywhere in feature code. Always reference `AppSpacing`, `AppTheme`, or the SwiftUI environment's color scheme.

---

## Summary

| Principle | How It's Enforced |
|-----------|-------------------|
| Scope isolation | Each feature has its own `Model/`, `View/`, `ViewModel/`, `Repository/` |
| Preview-driven | Every view has `#Preview` with stub data. ModelStub + ViewModelStub mandatory. |
| Reusability | `Core/Components/`, `Shared/Views/`, `Core/Extensions/` |
| Extension-heavy | Custom ViewModifiers, Foundation helpers, entity stubs — all via extensions |
| Consistent styling | `Core/Theme/` — no hard-coded colors, spacing, or font sizes |
| Clean data flow | View → ViewModel → Repository → NetworkService. No shortcuts. |
| Testability | Protocol-based repositories, mock injection, `@Observable` ViewModels |
| No code generation | No third-party macros for models. Hand-written `Codable` conformance. |
| Async/await | All asynchronous work uses structured concurrency. No Combine for data flow. |
| Type safety | `Route` enum for navigation, `AppError` enum for errors, `Endpoint` enum for API |
