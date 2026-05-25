# Architecture Examples — iOS SwiftUI MVVM

Complete working examples showing all architecture layers and patterns.

---

## State Management

### @Observable — Primary Pattern (iOS 17+)

All ViewModels use the `@Observable` macro with `@MainActor`. Properties are automatically tracked.

```swift
@Observable @MainActor
class ProductViewModel {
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
            errorMessage = nil
        case .failure(let error):
            errorMessage = error.userMessage
        }
    }
}
```

### Property Wrapper Usage

| Wrapper | Where | When |
|---------|-------|------|
| `@State` | View | Local value-type state: booleans, strings, numbers, sheet state |
| `@State` | Screen | Owning an `@Observable` ViewModel instance |
| `@Binding` | Child View | Two-way communication with parent |
| `@Bindable` | View | Creating bindings to `@Observable` ViewModel properties |
| `@Environment` | View | Accessing shared dependencies (DependencyContainer, AppState, AppRouter) |

### What NOT to do

```swift
// ❌ WRONG — Don't use ObservableObject for new code
class ProductViewModel: ObservableObject {
    @Published var products: [ProductModel] = []
}

// ✅ CORRECT — Use @Observable
@Observable
class ProductViewModel {
    var products: [ProductModel] = []
}

// ❌ WRONG — Don't use @StateObject for new code
@StateObject private var viewModel = ProductViewModel()

// ✅ CORRECT — Use @State with @Observable
@State private var viewModel = ProductViewModel(repository: ...)

// ❌ WRONG — Don't use @ObservedObject
@ObservedObject var viewModel: ProductViewModel

// ✅ CORRECT — Just pass as parameter, @Observable handles tracking
let viewModel: ProductViewModel
```

### ObservableObject Fallback (pre-iOS 17 only)

```swift
class ProductViewModel: ObservableObject {
    @Published var products: [ProductModel] = []
    @Published var isLoading = false
    @Published var errorMessage: String?
    
    private let repository: ProductRepository
    
    init(repository: ProductRepository) {
        self.repository = repository
    }
    
    @MainActor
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

// View usage with ObservableObject:
struct ProductScreen: View {
    @StateObject private var viewModel: ProductViewModel
    
    init(repository: ProductRepository) {
        _viewModel = StateObject(wrappedValue: ProductViewModel(repository: repository))
    }
    
    var body: some View {
        ProductListView(viewModel: viewModel)
            .task { await viewModel.fetchProducts() }
    }
}
```

---

## Model Layer

### Model with Codable + Identifiable

```swift
// Features/{Feature}/Model/{Feature}Model.swift
import Foundation

struct ProductModel: Codable, Identifiable, Hashable {
    let id: String
    let name: String
    let description: String
    let price: Double
    let imageURL: URL?
    let category: String
    let isAvailable: Bool
    let createdAt: Date
    
    enum CodingKeys: String, CodingKey {
        case id
        case name
        case description
        case price
        case imageURL = "image_url"
        case category
        case isAvailable = "is_available"
        case createdAt = "created_at"
    }
}
```

### Model Stub

```swift
// Features/{Feature}/Model/{Feature}ModelStub.swift
#if DEBUG
import Foundation

extension ProductModel {
    static var stub: ProductModel {
        ProductModel(
            id: "prod-001",
            name: "Wireless Headphones",
            description: "Premium noise-cancelling headphones with 30-hour battery life",
            price: 299.99,
            imageURL: URL(string: "https://example.com/images/headphones.jpg"),
            category: "Electronics",
            isAvailable: true,
            createdAt: Date(timeIntervalSince1970: 1700000000)
        )
    }
    
    static var stubs: [ProductModel] {
        [
            .stub,
            ProductModel(
                id: "prod-002",
                name: "Smart Watch",
                description: "Fitness tracking smartwatch with heart rate monitor",
                price: 199.99,
                imageURL: URL(string: "https://example.com/images/watch.jpg"),
                category: "Electronics",
                isAvailable: true,
                createdAt: Date(timeIntervalSince1970: 1700100000)
            ),
            ProductModel(
                id: "prod-003",
                name: "Laptop Stand",
                description: "Ergonomic aluminum laptop stand",
                price: 79.99,
                imageURL: nil,
                category: "Accessories",
                isAvailable: false,
                createdAt: Date(timeIntervalSince1970: 1700200000)
            ),
        ]
    }
    
    // MARK: - Edge-Case Variants
    
    static var stubLongText: ProductModel {
        ProductModel(
            id: "prod-long",
            name: "Premium Wireless Noise-Cancelling Over-Ear Headphones with Active Transparency Mode and Spatial Audio Support",
            description: "These premium headphones feature industry-leading noise cancellation technology with 40-hour battery life, multipoint Bluetooth connectivity, high-resolution audio codec support including LDAC and aptX Adaptive, comfortable memory foam ear cushions with cooling gel, and a foldable design for easy portability during travel.",
            price: 99999.99,
            imageURL: URL(string: "https://example.com/images/headphones-long.jpg"),
            category: "Electronics & Audio Equipment",
            isAvailable: true,
            createdAt: Date(timeIntervalSince1970: 0)  // Epoch boundary
        )
    }
    
    static var stubNilOptionals: ProductModel {
        ProductModel(
            id: "prod-nil",
            name: "Basic Item",
            description: "Minimal product",
            price: 0,
            imageURL: nil,
            category: "Uncategorized",
            isAvailable: false,
            createdAt: Date(timeIntervalSince1970: 0)
        )
    }
    
    static var stubEmpty: ProductModel {
        ProductModel(
            id: "",
            name: "",
            description: "",
            price: 0,
            imageURL: nil,
            category: "",
            isAvailable: false,
            createdAt: Date(timeIntervalSince1970: 0)
        )
    }
}
#endif
```

---

## ViewModel Layer

### Full ViewModel

```swift
// Features/{Feature}/ViewModel/{Feature}ViewModel.swift
import Foundation

@Observable @MainActor
class ProductViewModel {
    // MARK: - Published State
    var products: [ProductModel] = []
    var selectedProduct: ProductModel?
    var isLoading = false
    var errorMessage: String?
    
    // MARK: - Dependencies
    private let repository: ProductRepository
    
    // MARK: - Init
    init(repository: ProductRepository) {
        self.repository = repository
    }
    
    // MARK: - Actions
    func fetchProducts() async {
        isLoading = true
        defer { isLoading = false }
        
        let result = await repository.getProducts()
        switch result {
        case .success(let data):
            products = data
            errorMessage = nil
        case .failure(let error):
            errorMessage = error.userMessage
        }
    }
    
    func selectProduct(_ product: ProductModel) {
        selectedProduct = product
    }
    
    func deleteProduct(_ product: ProductModel) async {
        let result = await repository.deleteProduct(id: product.id)
        switch result {
        case .success:
            products.removeAll { $0.id == product.id }
            if selectedProduct?.id == product.id {
                selectedProduct = nil
            }
        case .failure(let error):
            errorMessage = error.userMessage
        }
    }
    
    func clearError() {
        errorMessage = nil
    }
}
```

### ViewModel Stub

```swift
// Features/{Feature}/ViewModel/{Feature}ViewModelStub.swift
#if DEBUG
import Foundation

extension ProductViewModel {
    static func mock(
        products: [ProductModel] = ProductModel.stubs,
        selectedProduct: ProductModel? = nil,
        isLoading: Bool = false,
        errorMessage: String? = nil
    ) -> ProductViewModel {
        let viewModel = ProductViewModel(repository: MockProductRepository())
        viewModel.products = products
        viewModel.selectedProduct = selectedProduct
        viewModel.isLoading = isLoading
        viewModel.errorMessage = errorMessage
        return viewModel
    }
}

private class MockProductRepository: ProductRepository {
    func getProducts() async -> Result<[ProductModel], AppError> {
        .success(ProductModel.stubs)
    }
    
    func getProduct(id: String) async -> Result<ProductModel, AppError> {
        .success(.stub)
    }
    
    func createProduct(_ product: ProductModel) async -> Result<ProductModel, AppError> {
        .success(.stub)
    }
    
    func deleteProduct(id: String) async -> Result<Void, AppError> {
        .success(())
    }
}
#endif
```

---

## View Layer

### Screen (owns ViewModel)

```swift
// Features/{Feature}/View/{Feature}Screen.swift
import SwiftUI

struct ProductScreen: View {
    @Environment(DependencyContainer.self) private var container
    @State private var viewModel: ProductViewModel?
    
    var body: some View {
        Group {
            if let viewModel {
                ProductListView(viewModel: viewModel)
            } else {
                LoadingView()
            }
        }
        .navigationTitle("Products")
        .task {
            if viewModel == nil {
                let vm = ProductViewModel(repository: container.productRepository)
                viewModel = vm
                await vm.fetchProducts()
            }
        }
        .alert(
            "Error",
            isPresented: .init(
                get: { viewModel?.errorMessage != nil },
                set: { if !$0 { viewModel?.clearError() } }
            )
        ) {
            Button("OK") { viewModel?.clearError() }
        } message: {
            Text(viewModel?.errorMessage ?? "")
        }
    }
}

#Preview {
    NavigationStack {
        ProductScreen()
    }
    .environment(DependencyContainer())
}
```

**Alternative Screen pattern** (simpler, when DI container not needed in previews):

```swift
struct ProductScreen: View {
    @State private var viewModel: ProductViewModel
    
    init(viewModel: ProductViewModel) {
        _viewModel = State(initialValue: viewModel)
    }
    
    var body: some View {
        ProductListView(viewModel: viewModel)
            .navigationTitle("Products")
            .task { await viewModel.fetchProducts() }
    }
}

#Preview {
    NavigationStack {
        ProductScreen(viewModel: .mock())
    }
}

#Preview("Loading") {
    NavigationStack {
        ProductScreen(viewModel: .mock(isLoading: true))
    }
}

#Preview("Error") {
    NavigationStack {
        ProductScreen(viewModel: .mock(products: [], errorMessage: "Network unavailable"))
    }
}

#Preview("Empty") {
    NavigationStack {
        ProductScreen(viewModel: .mock(products: []))
    }
}
```

### View (pure UI)

```swift
// Features/{Feature}/View/ProductListView.swift
import SwiftUI

struct ProductListView: View {
    let viewModel: ProductViewModel
    
    var body: some View {
        Group {
            if viewModel.isLoading {
                LoadingView()
            } else if viewModel.products.isEmpty {
                EmptyStateView(
                    icon: "bag",
                    message: "No products found",
                    actionTitle: "Refresh"
                ) {
                    Task { await viewModel.fetchProducts() }
                }
            } else {
                productList
            }
        }
    }
    
    private var productList: some View {
        List(viewModel.products) { product in
            ProductRow(product: product)
                .swipeActions(edge: .trailing) {
                    Button(role: .destructive) {
                        Task { await viewModel.deleteProduct(product) }
                    } label: {
                        Label("Delete", systemImage: "trash")
                    }
                }
        }
        .refreshable {
            await viewModel.fetchProducts()
        }
    }
}

#Preview {
    ProductListView(viewModel: .mock())
}

#Preview("Empty") {
    ProductListView(viewModel: .mock(products: []))
}

#Preview("Loading") {
    ProductListView(viewModel: .mock(isLoading: true))
}
```

### Feature Component

```swift
// Features/{Feature}/View/ProductRow.swift
import SwiftUI

struct ProductRow: View {
    let product: ProductModel
    
    var body: some View {
        HStack(spacing: AppSpacing.md) {
            AsyncImage(url: product.imageURL) { image in
                image
                    .resizable()
                    .aspectRatio(contentMode: .fill)
            } placeholder: {
                Color.gray.opacity(0.2)
            }
            .frame(width: 60, height: 60)
            .clipShape(RoundedRectangle(cornerRadius: AppRadius.sm))
            
            VStack(alignment: .leading, spacing: AppSpacing.xs) {
                Text(product.name)
                    .font(.headline)
                
                Text(product.description)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
                    .lineLimit(2)
                
                Text(product.price, format: .currency(code: "USD"))
                    .font(.subheadline)
                    .fontWeight(.semibold)
                    .foregroundStyle(.primary)
            }
            
            Spacer()
            
            if !product.isAvailable {
                Text("Sold Out")
                    .font(.caption)
                    .foregroundStyle(.red)
                    .padding(.horizontal, AppSpacing.sm)
                    .padding(.vertical, AppSpacing.xs)
                    .background(Color.red.opacity(0.1))
                    .clipShape(Capsule())
            }
        }
        .padding(.vertical, AppSpacing.xs)
    }
}

#Preview {
    List {
        ProductRow(product: .stub)
        ProductRow(product: ProductModel.stubs[2]) // Sold out variant
    }
}
```

---

## Repository Layer

### Protocol

```swift
// Features/{Feature}/Repository/{Feature}Repository.swift
import Foundation

protocol ProductRepository {
    func getProducts() async -> Result<[ProductModel], AppError>
    func getProduct(id: String) async -> Result<ProductModel, AppError>
    func createProduct(_ product: ProductModel) async -> Result<ProductModel, AppError>
    func updateProduct(_ product: ProductModel) async -> Result<ProductModel, AppError>
    func deleteProduct(id: String) async -> Result<Void, AppError>
}
```

### Implementation

```swift
// Features/{Feature}/Repository/{Feature}RepositoryImpl.swift
import Foundation

final class ProductRepositoryImpl: ProductRepository {
    private let networkService: NetworkService
    
    init(networkService: NetworkService) {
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
    
    func updateProduct(_ product: ProductModel) async -> Result<ProductModel, AppError> {
        await networkService.request(endpoint: .updateProduct(id: product.id, body: product))
    }
    
    func deleteProduct(id: String) async -> Result<Void, AppError> {
        await networkService.request(endpoint: .deleteProduct(id: id))
    }
}
```

---

## Dependency Injection

### DependencyContainer

```swift
// App/DI/DependencyContainer.swift
import Foundation

@Observable
class DependencyContainer {
    // Core Services
    let networkService: NetworkService
    let sessionService: SessionService
    
    // Repositories — lazy initialization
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

### AppState

```swift
// App/AppState.swift
import Foundation

@Observable
class AppState {
    var isAuthenticated = false
    var currentUser: UserModel?
    
    func login(user: UserModel, token: String) {
        currentUser = user
        isAuthenticated = true
    }
    
    func logout() {
        currentUser = nil
        isAuthenticated = false
    }
}
```

### App Entry Point

```swift
// App/ProjectNameApp.swift
import SwiftUI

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

---

## App Root Structure — Splash + Auth Gate + TabView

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
        .environment(DependencyContainer())
}
```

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

---

## Error Handling

### AppError

```swift
// Core/Utils/AppError.swift
import Foundation

enum AppError: Error, Equatable, LocalizedError {
    case network(NetworkErrorReason)
    case decoding(String)
    case unauthorized
    case server(statusCode: Int, message: String?)
    case validation(String)
    case unknown
    
    var userMessage: String {
        switch self {
        case .network(let reason):          return reason.userMessage
        case .decoding:                     return "Unable to process server response."
        case .unauthorized:                 return "Session expired. Please log in again."
        case .server(_, let message):       return message ?? "Something went wrong. Please try again."
        case .validation(let message):      return message
        case .unknown:                      return "An unexpected error occurred."
        }
    }
    
    var errorDescription: String? { userMessage }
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
        case .notConnectedToInternet, .networkConnectionLost:   return .noConnection
        case .timedOut:                                         return .timeout
        default:                                                return .invalidResponse
        }
    }
}
```

---

## Extensions

### Custom View Modifiers

```swift
// Core/Extensions/ViewModifiers.swift
import SwiftUI

extension View {
    func loadingOverlay(_ isLoading: Bool) -> some View {
        overlay {
            if isLoading {
                ZStack {
                    Color.black.opacity(0.3).ignoresSafeArea()
                    ProgressView()
                        .controlSize(.large)
                        .tint(.white)
                }
            }
        }
        .animation(.easeInOut(duration: 0.2), value: isLoading)
    }
    
    @ViewBuilder
    func `if`<Content: View>(_ condition: Bool, transform: (Self) -> Content) -> some View {
        if condition {
            transform(self)
        } else {
            self
        }
    }
    
    func cardStyle() -> some View {
        self
            .padding(AppSpacing.md)
            .background(Color(.systemBackground))
            .clipShape(RoundedRectangle(cornerRadius: AppRadius.md))
            .shadow(color: .black.opacity(0.08), radius: 8, y: 4)
    }
    
    func sectionHeader() -> some View {
        self
            .font(.headline)
            .foregroundStyle(.primary)
            .frame(maxWidth: .infinity, alignment: .leading)
            .padding(.horizontal, AppSpacing.md)
            .padding(.top, AppSpacing.lg)
            .padding(.bottom, AppSpacing.sm)
    }
}
```

### Date Formatting

```swift
// Core/Extensions/DateFormatting.swift
import Foundation

extension Date {
    var displayDate: String {
        formatted(.dateTime.day().month(.wide).year())
    }
    
    var shortDate: String {
        formatted(.dateTime.day().month(.abbreviated).year())
    }
    
    var timeAgo: String {
        let formatter = RelativeDateTimeFormatter()
        formatter.unitsStyle = .abbreviated
        return formatter.localizedString(for: self, relativeTo: .now)
    }
    
    var isToday: Bool { Calendar.current.isDateInToday(self) }
    var isYesterday: Bool { Calendar.current.isDateInYesterday(self) }
}
```

### String Validation

```swift
// Core/Extensions/StringValidation.swift
import Foundation

extension String {
    var isValidEmail: Bool {
        let pattern = #"^[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"#
        return range(of: pattern, options: .regularExpression) != nil
    }
    
    var isNotEmpty: Bool { !isEmpty }
    
    var trimmed: String {
        trimmingCharacters(in: .whitespacesAndNewlines)
    }
    
    func isMinLength(_ length: Int) -> Bool {
        count >= length
    }
}
```

---

## Persistence

### SessionService

```swift
// Core/Storage/SessionService.swift
import Foundation
import Security

protocol SessionService: Sendable {
    var accessToken: String? { get set }
    var refreshToken: String? { get set }
    var userId: String? { get set }
    var isAuthenticated: Bool { get }
    func clearSession()
}

final class SessionServiceImpl: SessionService {
    private let defaults: UserDefaults
    private let serviceName: String
    
    init(defaults: UserDefaults = .standard, serviceName: String = Bundle.main.bundleIdentifier ?? "app") {
        self.defaults = defaults
        self.serviceName = serviceName
    }
    
    // MARK: - Keychain Storage (sensitive)
    
    var accessToken: String? {
        get { keychainRead(key: Keys.accessToken) }
        set { keychainWrite(key: Keys.accessToken, value: newValue) }
    }
    
    var refreshToken: String? {
        get { keychainRead(key: Keys.refreshToken) }
        set { keychainWrite(key: Keys.refreshToken, value: newValue) }
    }
    
    // MARK: - UserDefaults Storage (non-sensitive)
    
    var userId: String? {
        get { defaults.string(forKey: Keys.userId) }
        set { defaults.set(newValue, forKey: Keys.userId) }
    }
    
    var isAuthenticated: Bool { accessToken != nil }
    
    func clearSession() {
        keychainDelete(key: Keys.accessToken)
        keychainDelete(key: Keys.refreshToken)
        defaults.removeObject(forKey: Keys.userId)
    }
    
    // MARK: - Keychain Helpers
    
    private func keychainRead(key: String) -> String? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: serviceName,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne,
        ]
        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        guard status == errSecSuccess, let data = result as? Data else { return nil }
        return String(data: data, encoding: .utf8)
    }
    
    private func keychainWrite(key: String, value: String?) {
        keychainDelete(key: key)
        guard let value, let data = value.data(using: .utf8) else { return }
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: serviceName,
            kSecAttrAccount as String: key,
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly,
        ]
        SecItemAdd(query as CFDictionary, nil)
    }
    
    private func keychainDelete(key: String) {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: serviceName,
            kSecAttrAccount as String: key,
        ]
        SecItemDelete(query as CFDictionary)
    }
    
    private enum Keys {
        static let accessToken = "session.access_token"
        static let refreshToken = "session.refresh_token"
        static let userId = "session.user_id"
    }
}
```

---

## Theming

### AppSpacing

```swift
// Core/Theme/AppSpacing.swift
import Foundation

enum AppSpacing {
    static let xxs: CGFloat = 2
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
    static let xl: CGFloat = 32
    static let xxl: CGFloat = 48
}
```

### AppRadius

```swift
// Core/Theme/AppRadius.swift
import Foundation

enum AppRadius {
    static let xs: CGFloat = 4    // Subtle rounding — tags, badges
    static let sm: CGFloat = 8    // Cards, inputs
    static let md: CGFloat = 12   // Buttons, list rows
    static let lg: CGFloat = 16   // Sheets, modals
    static let xl: CGFloat = 24   // Large cards, panels
    static let full: CGFloat = .infinity  // Capsule shape
}
```

### AppTheme

```swift
// Core/Theme/AppTheme.swift
import SwiftUI

enum AppTheme {
    // MARK: - Colors (contrast ratios vs white background)
    static let primaryColor = Color.accentColor       // 4.5:1 — AA body text ✓
    static let destructiveColor = Color.red           // 4.0:1 — AA large text ✓ (pair with icon)
    static let successColor = Color.green             // 3.2:1 — AA large text ✓ (pair with icon)
    static let warningColor = Color.orange            // 3.1:1 — AA UI components ✓ (pair with icon)
    
    // MARK: - Typography (all scalable — no fixed sizes)
    static let largeTitleFont = Font.largeTitle.weight(.bold)
    static let bodyFont = Font.body
    static let captionFont = Font.caption
}
```

---

## Constants

```swift
// Core/Constants/AppConstants.swift
import Foundation

enum AppConstants {
    static let appName = "ProjectName"
    static let pageSize = 20
    static let requestTimeout: TimeInterval = 30
    static let maxRetries = 3
    static let animationDuration: TimeInterval = 0.3
}
```

```swift
// Core/Constants/ApiEndpoints.swift
import Foundation

enum ApiEndpoints {
    static let baseHost = "api.example.com"
    static let apiVersion = "v1"
}
```

---

## Core Components

### AppButton

```swift
// Core/Components/AppButton.swift
import SwiftUI

struct AppButton: View {
    let title: String
    let style: Style
    let isLoading: Bool
    let action: () -> Void
    
    init(
        _ title: String,
        style: Style = .primary,
        isLoading: Bool = false,
        action: @escaping () -> Void
    ) {
        self.title = title
        self.style = style
        self.isLoading = isLoading
        self.action = action
    }
    
    var body: some View {
        Button(action: action) {
            Group {
                if isLoading {
                    ProgressView()
                        .tint(style.foregroundColor)
                } else {
                    Text(title)
                        .fontWeight(.semibold)
                }
            }
            .frame(maxWidth: .infinity)
            .frame(height: 48)
        }
        .buttonStyle(.plain)
        .foregroundStyle(style.foregroundColor)
        .background(style.backgroundColor)
        .clipShape(RoundedRectangle(cornerRadius: AppRadius.md))
        .disabled(isLoading)
    }
    
    enum Style {
        case primary, secondary, destructive
        
        var backgroundColor: Color {
            switch self {
            case .primary:      return .accentColor
            case .secondary:    return Color(.systemGray5)
            case .destructive:  return .red
            }
        }
        
        var foregroundColor: Color {
            switch self {
            case .primary:      return .white
            case .secondary:    return .primary
            case .destructive:  return .white
            }
        }
    }
}

#Preview {
    VStack(spacing: AppSpacing.md) {
        AppButton("Continue", style: .primary) { }
        AppButton("Cancel", style: .secondary) { }
        AppButton("Delete Account", style: .destructive) { }
        AppButton("Loading...", isLoading: true) { }
    }
    .padding()
}
```

---

## Liquid Glass — iOS 26 Design Patterns

### Standard Components (Auto-Adopt)

These get Liquid Glass automatically — no code changes needed:

```swift
// TabView, NavigationStack, toolbars, sheets — all auto-adopt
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
        }
        .tabBarMinimizeBehavior(.onScrollDown) // Tab bar recedes on scroll
    }
}
```

### Custom Glass Controls

```swift
// Core/Components/GlassToolbar.swift
import SwiftUI

struct GlassToolbar: View {
    @Namespace private var namespace
    let actions: [ToolbarAction]
    
    var body: some View {
        GlassEffectContainer(spacing: 12) {
            HStack(spacing: 12) {
                ForEach(actions) { action in
                    Button {
                        action.handler()
                    } label: {
                        Image(systemName: action.icon)
                            .font(.title3)
                            .frame(width: 44, height: 44)
                    }
                    .glassEffect(.regular.interactive())
                    .glassEffectID(action.id, in: namespace)
                }
            }
        }
    }
}

struct ToolbarAction: Identifiable {
    let id: String
    let icon: String
    let handler: () -> Void
}

#Preview {
    GlassToolbar(actions: [
        ToolbarAction(id: "undo", icon: "arrow.uturn.backward") { },
        ToolbarAction(id: "redo", icon: "arrow.uturn.forward") { },
        ToolbarAction(id: "share", icon: "square.and.arrow.up") { },
    ])
    .padding()
}
```

### Glass Button Styles

```swift
// Using system glass button styles
struct ActionBar: View {
    var body: some View {
        HStack(spacing: AppSpacing.md) {
            Button("Cancel") { }
                .buttonStyle(.glass)
            
            Button("Confirm") { }
                .buttonStyle(.glassProminent)
        }
    }
}

#Preview {
    ActionBar()
        .padding()
}
```

### Glass Effect with Transitions

```swift
struct ExpandableToolbar: View {
    @State private var isExpanded = false
    @Namespace private var namespace
    
    var body: some View {
        GlassEffectContainer(spacing: 16) {
            HStack(spacing: 16) {
                Image(systemName: "pencil")
                    .frame(width: 56, height: 56)
                    .font(.title2)
                    .glassEffect()
                    .glassEffectID("pencil", in: namespace)
                
                if isExpanded {
                    Image(systemName: "eraser.fill")
                        .frame(width: 56, height: 56)
                        .font(.title2)
                        .glassEffect()
                        .glassEffectID("eraser", in: namespace)
                    
                    Image(systemName: "scissors")
                        .frame(width: 56, height: 56)
                        .font(.title2)
                        .glassEffect()
                        .glassEffectID("scissors", in: namespace)
                }
            }
        }
        
        Button(isExpanded ? "Collapse" : "Expand") {
            withAnimation { isExpanded.toggle() }
        }
        .buttonStyle(.glass)
    }
}

#Preview {
    ExpandableToolbar()
        .padding()
}
```

### Media Overlay with Clear Glass

```swift
struct MediaPlayerOverlay: View {
    let isPlaying: Bool
    let onPlayPause: () -> Void
    
    var body: some View {
        Button {
            onPlayPause()
        } label: {
            Image(systemName: isPlaying ? "pause.fill" : "play.fill")
                .font(.largeTitle)
                .frame(width: 72, height: 72)
        }
        // Clear variant for visually rich backgrounds
        .glassEffect(.clear.interactive(), in: .circle)
    }
}

#Preview {
    ZStack {
        Color.blue.gradient.ignoresSafeArea()
        MediaPlayerOverlay(isPlaying: false) { }
    }
}
```

### Scroll Edge Effect for Custom Bars

```swift
struct CustomBottomBar: View {
    var body: some View {
        ScrollView {
            LazyVStack {
                ForEach(0..<50) { i in
                    Text("Item \(i)")
                        .frame(maxWidth: .infinity)
                        .padding()
                }
            }
        }
        .safeAreaBar(edge: .bottom) {
            HStack {
                Button("Action 1") { }
                    .buttonStyle(.glass)
                Button("Action 2") { }
                    .buttonStyle(.glass)
            }
            .padding()
        }
    }
}

#Preview {
    CustomBottomBar()
}
```

---

## Assets & Fonts

### SF Symbol Usage

```swift
// Prefer SF Symbols with symbol effects
Image(systemName: "heart.fill")
    .symbolEffect(.bounce, value: isFavorited)

Image(systemName: "arrow.clockwise")
    .symbolEffect(.rotate, isActive: isLoading)

Image(systemName: "bell")
    .symbolEffect(.pulse, isActive: hasNotification)

// Symbol rendering modes
Image(systemName: "chart.bar.fill")
    .symbolRenderingMode(.hierarchical)
    .foregroundStyle(.blue)

Image(systemName: "cloud.sun.rain.fill")
    .symbolRenderingMode(.multicolor)
```

### Custom Font Extension

```swift
// Core/Extensions/AppFonts.swift
import SwiftUI

extension Font {
    static func appFont(_ style: AppFontStyle, size: CGFloat) -> Font {
        .custom(style.rawValue, size: size, relativeTo: style.textStyle)
    }
    
    // Convenience accessors
    static var appTitle: Font { appFont(.bold, size: 28) }
    static var appHeadline: Font { appFont(.medium, size: 18) }
    static var appBody: Font { appFont(.regular, size: 16) }
    static var appCaption: Font { appFont(.regular, size: 12) }
}

enum AppFontStyle: String {
    case regular = "BrandFont-Regular"
    case medium = "BrandFont-Medium"
    case bold = "BrandFont-Bold"
    
    var textStyle: Font.TextStyle {
        switch self {
        case .regular: return .body
        case .medium: return .headline
        case .bold: return .title
        }
    }
}
```

### Asset Catalog Organization

```
Assets.xcassets/
├── AppIcon.appiconset/          # Layered icon (foreground, middle, background)
├── Colors/
│   ├── AccentColor.colorset/    # With light + dark variants
│   ├── BrandPrimary.colorset/
│   └── SurfaceBackground.colorset/
├── Images/
│   ├── Illustrations/
│   │   ├── EmptyState.imageset/
│   │   └── Onboarding1.imageset/
│   └── Logos/
│       └── AppLogo.imageset/
└── Symbols/                      # Custom SF Symbol exports
    └── custom.symbol.imageset/
```

---

## Testing

### Swift Testing Framework

```swift
import Testing
@testable import ProjectName

@Suite("ProductViewModel Tests")
struct ProductViewModelTests {
    
    @Test("Fetches products successfully")
    func fetchProducts_success() async {
        let mockRepo = StubProductRepository(
            getProductsResult: .success(ProductModel.stubs)
        )
        let viewModel = ProductViewModel(repository: mockRepo)
        
        await viewModel.fetchProducts()
        
        #expect(viewModel.products.count == 3)
        #expect(viewModel.isLoading == false)
        #expect(viewModel.errorMessage == nil)
    }
    
    @Test("Sets error message on failure")
    func fetchProducts_failure() async {
        let mockRepo = StubProductRepository(
            getProductsResult: .failure(.network(.noConnection))
        )
        let viewModel = ProductViewModel(repository: mockRepo)
        
        await viewModel.fetchProducts()
        
        #expect(viewModel.products.isEmpty)
        #expect(viewModel.errorMessage == "No internet connection.")
    }
    
    @Test("Deletes product from list")
    func deleteProduct_removesFromList() async {
        let mockRepo = StubProductRepository(
            getProductsResult: .success(ProductModel.stubs),
            deleteResult: .success(())
        )
        let viewModel = ProductViewModel(repository: mockRepo)
        await viewModel.fetchProducts()
        
        let productToDelete = viewModel.products[0]
        await viewModel.deleteProduct(productToDelete)
        
        #expect(!viewModel.products.contains(productToDelete))
    }
}

// Configurable stub for tests
struct StubProductRepository: ProductRepository {
    var getProductsResult: Result<[ProductModel], AppError> = .success([])
    var getProductResult: Result<ProductModel, AppError> = .success(.stub)
    var createResult: Result<ProductModel, AppError> = .success(.stub)
    var deleteResult: Result<Void, AppError> = .success(())
    
    func getProducts() async -> Result<[ProductModel], AppError> { getProductsResult }
    func getProduct(id: String) async -> Result<ProductModel, AppError> { getProductResult }
    func createProduct(_ product: ProductModel) async -> Result<ProductModel, AppError> { createResult }
    func updateProduct(_ product: ProductModel) async -> Result<ProductModel, AppError> { createResult }
    func deleteProduct(id: String) async -> Result<Void, AppError> { deleteResult }
}
```
