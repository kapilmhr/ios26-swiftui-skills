# Routing & Networking — iOS SwiftUI

Navigation and network layer implementation details.

---

## Navigation

### Route Enum

```swift
// Navigation/Route.swift
import Foundation

enum Route: Hashable {
    // Main tabs
    case home
    case search
    case profile
    
    // Features
    case productList
    case productDetail(id: String)
    case cart
    case checkout
    
    // Auth
    case login
    case register
    case forgotPassword
    
    // Settings
    case settings
    case editProfile
    case notifications
}
```

### AppRouter

```swift
// Navigation/AppRouter.swift
import SwiftUI

@Observable
class AppRouter {
    var path = NavigationPath()
    var presentedSheet: Route?
    var presentedFullScreen: Route?
    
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
    
    func present(sheet route: Route) {
        presentedSheet = route
    }
    
    func present(fullScreen route: Route) {
        presentedFullScreen = route
    }
    
    func dismiss() {
        presentedSheet = nil
        presentedFullScreen = nil
    }
}
```

### MainTabView

```swift
// Navigation/MainTabView.swift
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

### Deep Link Handling

```swift
// Navigation/DeepLinkHandler.swift
import Foundation

struct DeepLinkHandler {
    func route(from url: URL) -> Route? {
        guard let components = URLComponents(url: url, resolvingAgainstBaseURL: false) else {
            return nil
        }
        
        let pathComponents = components.path.split(separator: "/").map(String.init)
        
        switch pathComponents.first {
        case "products":
            if let id = pathComponents.dropFirst().first {
                return .productDetail(id: id)
            }
            return .productList
        case "profile":
            return .profile
        case "settings":
            return .settings
        default:
            return nil
        }
    }
}
```

### Navigation Rules

1. All routes defined in `Route` enum — no string-based navigation
2. Use `NavigationStack` with `NavigationPath` — not `NavigationView`
3. `AppRouter` injected via `.environment()` — accessible anywhere
4. Use associated values for route parameters (IDs, filters)
5. Sheets and full-screen covers managed through `AppRouter`
6. Deep links convert URLs to `Route` enum values
7. Each tab has its own `NavigationStack` — independent nav per tab

---

## NetworkService

### Protocol

```swift
// Network/NetworkService.swift
import Foundation

protocol NetworkService {
    func request<T: Decodable>(endpoint: Endpoint) async -> Result<T, AppError>
    func request(endpoint: Endpoint) async -> Result<Void, AppError>
}
```

### Implementation

```swift
final class NetworkServiceImpl: NetworkService {
    private let session: URLSession
    private let decoder: JSONDecoder
    private let sessionService: SessionService
    
    init(
        session: URLSession = .shared,
        decoder: JSONDecoder = {
            let decoder = JSONDecoder()
            decoder.dateDecodingStrategy = .iso8601
            decoder.keyDecodingStrategy = .useDefaultKeys
            return decoder
        }(),
        sessionService: SessionService = SessionServiceImpl()
    ) {
        self.session = session
        self.decoder = decoder
        self.sessionService = sessionService
    }
    
    func request<T: Decodable>(endpoint: Endpoint) async -> Result<T, AppError> {
        do {
            var request = endpoint.urlRequest
            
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
                sessionService.clearSession()
                return .failure(.unauthorized)
            case 400...499:
                let message = try? decoder.decode(ErrorResponse.self, from: data).message
                return .failure(.server(statusCode: httpResponse.statusCode, message: message))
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
    
    func request(endpoint: Endpoint) async -> Result<Void, AppError> {
        do {
            var request = endpoint.urlRequest
            
            if let token = sessionService.accessToken {
                request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
            }
            
            let (_, response) = try await session.data(for: request)
            
            guard let httpResponse = response as? HTTPURLResponse else {
                return .failure(.network(.invalidResponse))
            }
            
            switch httpResponse.statusCode {
            case 200...299:
                return .success(())
            case 401:
                sessionService.clearSession()
                return .failure(.unauthorized)
            default:
                return .failure(.server(statusCode: httpResponse.statusCode, message: nil))
            }
        } catch let error as URLError {
            return .failure(.network(.from(error)))
        } catch {
            return .failure(.unknown)
        }
    }
}

private struct ErrorResponse: Decodable {
    let message: String
}
```

---

## Endpoint

```swift
// Network/Endpoint.swift
import Foundation

enum Endpoint {
    // Products
    case products
    case productDetail(id: String)
    case createProduct(body: Encodable)
    case updateProduct(id: String, body: Encodable)
    case deleteProduct(id: String)
    
    // Auth
    case login(email: String, password: String)
    case register(body: Encodable)
    case refreshToken(token: String)
    
    var path: String {
        switch self {
        case .products:                     return "/api/v1/products"
        case .productDetail(let id):        return "/api/v1/products/\(id)"
        case .createProduct:                return "/api/v1/products"
        case .updateProduct(let id, _):     return "/api/v1/products/\(id)"
        case .deleteProduct(let id):        return "/api/v1/products/\(id)"
        case .login:                        return "/api/v1/auth/login"
        case .register:                     return "/api/v1/auth/register"
        case .refreshToken:                 return "/api/v1/auth/refresh"
        }
    }
    
    var method: HTTPMethod {
        switch self {
        case .products, .productDetail:     return .get
        case .createProduct, .login,
             .register, .refreshToken:      return .post
        case .updateProduct:                return .put
        case .deleteProduct:                return .delete
        }
    }
    
    var body: (any Encodable)? {
        switch self {
        case .createProduct(let body):          return body
        case .updateProduct(_, let body):       return body
        case .login(let email, let password):   return LoginRequest(email: email, password: password)
        case .register(let body):              return body
        case .refreshToken(let token):         return RefreshRequest(refreshToken: token)
        default:                               return nil
        }
    }
    
    var queryItems: [URLQueryItem]? {
        switch self {
        default: return nil
        }
    }
    
    var urlRequest: URLRequest {
        var components = URLComponents()
        components.scheme = "https"
        components.host = ApiEndpoints.baseHost
        components.path = path
        components.queryItems = queryItems
        
        guard let url = components.url else {
            fatalError("Invalid URL for endpoint: \(path)")
        }
        
        var request = URLRequest(url: url)
        request.httpMethod = method.rawValue
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.setValue("application/json", forHTTPHeaderField: "Accept")
        request.timeoutInterval = AppConstants.requestTimeout
        
        if let body {
            request.httpBody = try? JSONEncoder().encode(body)
        }
        
        return request
    }
}

struct LoginRequest: Encodable {
    let email: String
    let password: String
}

struct RefreshRequest: Encodable {
    let refreshToken: String
}
```

---

## HTTPMethod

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

## Networking Rules

1. `NetworkService` is protocol-defined — enables mock injection
2. Uses `Result<T, AppError>` — never throws from public interface
3. Token injection happens automatically via `SessionService`
4. 401 responses auto-clear session (force logout flow)
5. `Endpoint` enum is the single source of truth for all API paths
6. Use `AppConfig.baseURL` (via `ApiEndpoints.baseHost`) — no hard-coded URLs
7. JSON decoding uses `.iso8601` date strategy by default
8. Request bodies use `Encodable` — type-safe serialization
