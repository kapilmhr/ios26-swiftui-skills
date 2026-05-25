# MVVM Templates — iOS SwiftUI

Copy-paste scaffolding templates. Replace `{Feature}` with your feature name (e.g., `Product`, `Auth`, `Profile`).

---

## Model Template

```swift
// Features/{Feature}/Model/{Feature}Model.swift
import Foundation

struct {Feature}Model: Codable, Identifiable, Hashable {
    let id: String
    // Add properties here
    
    enum CodingKeys: String, CodingKey {
        case id
        // Map API field names here
    }
}
```

---

## Model Stub Template

```swift
// Features/{Feature}/Model/{Feature}ModelStub.swift
#if DEBUG
import Foundation

extension {Feature}Model {
    static var stub: {Feature}Model {
        {Feature}Model(
            id: "stub-001"
            // Fill with realistic fake data
        )
    }
    
    static var stubs: [{Feature}Model] {
        [
            .stub,
            {Feature}Model(
                id: "stub-002"
                // Variant with different state
            ),
            {Feature}Model(
                id: "stub-003"
                // Variant with edge case (nil, empty, boundary values)
            ),
        ]
    }
}
#endif
```

---

## ViewModel Template

```swift
// Features/{Feature}/ViewModel/{Feature}ViewModel.swift
import Foundation

@Observable @MainActor
class {Feature}ViewModel {
    // MARK: - Published State
    var items: [{Feature}Model] = []
    var isLoading = false
    var errorMessage: String?
    
    // MARK: - Dependencies
    private let repository: {Feature}Repository
    
    // MARK: - Init
    init(repository: {Feature}Repository) {
        self.repository = repository
    }
    
    // MARK: - Actions
    func fetch() async {
        isLoading = true
        defer { isLoading = false }
        
        let result = await repository.getAll()
        switch result {
        case .success(let data):
            items = data
            errorMessage = nil
        case .failure(let error):
            errorMessage = error.userMessage
        }
    }
    
    func delete(_ item: {Feature}Model) async {
        let result = await repository.delete(id: item.id)
        switch result {
        case .success:
            items.removeAll { $0.id == item.id }
        case .failure(let error):
            errorMessage = error.userMessage
        }
    }
    
    func clearError() {
        errorMessage = nil
    }
}
```

---

## ViewModel Stub Template

```swift
// Features/{Feature}/ViewModel/{Feature}ViewModelStub.swift
#if DEBUG
import Foundation

extension {Feature}ViewModel {
    static func mock(
        items: [{Feature}Model] = {Feature}Model.stubs,
        isLoading: Bool = false,
        errorMessage: String? = nil
    ) -> {Feature}ViewModel {
        let viewModel = {Feature}ViewModel(repository: Mock{Feature}Repository())
        viewModel.items = items
        viewModel.isLoading = isLoading
        viewModel.errorMessage = errorMessage
        return viewModel
    }
}

private class Mock{Feature}Repository: {Feature}Repository {
    func getAll() async -> Result<[{Feature}Model], AppError> {
        .success({Feature}Model.stubs)
    }
    
    func get(id: String) async -> Result<{Feature}Model, AppError> {
        .success(.stub)
    }
    
    func create(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError> {
        .success(.stub)
    }
    
    func update(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError> {
        .success(.stub)
    }
    
    func delete(id: String) async -> Result<Void, AppError> {
        .success(())
    }
}
#endif
```

---

## Screen Template (owns ViewModel)

```swift
// Features/{Feature}/View/{Feature}Screen.swift
import SwiftUI

struct {Feature}Screen: View {
    @Environment(DependencyContainer.self) private var container
    @State private var viewModel: {Feature}ViewModel?
    
    var body: some View {
        Group {
            if let viewModel {
                {Feature}ListView(viewModel: viewModel)
            } else {
                LoadingView()
            }
        }
        .navigationTitle("{Feature}")
        .task {
            if viewModel == nil {
                let vm = {Feature}ViewModel(repository: container.{feature}Repository)
                viewModel = vm
                await vm.fetch()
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
        {Feature}Screen()
    }
    .environment(DependencyContainer())
}
```

**Alternative Screen pattern** (simpler, ViewModel passed in):

```swift
struct {Feature}Screen: View {
    @State private var viewModel: {Feature}ViewModel
    
    init(viewModel: {Feature}ViewModel) {
        _viewModel = State(initialValue: viewModel)
    }
    
    var body: some View {
        {Feature}ListView(viewModel: viewModel)
            .navigationTitle("{Feature}")
            .task { await viewModel.fetch() }
    }
}

#Preview {
    NavigationStack {
        {Feature}Screen(viewModel: .mock())
    }
}

#Preview("Loading") {
    NavigationStack {
        {Feature}Screen(viewModel: .mock(isLoading: true))
    }
}

#Preview("Error") {
    NavigationStack {
        {Feature}Screen(viewModel: .mock(items: [], errorMessage: "Network unavailable"))
    }
}

#Preview("Empty") {
    NavigationStack {
        {Feature}Screen(viewModel: .mock(items: []))
    }
}
```

---

## View Template (pure UI, no lifecycle)

```swift
// Features/{Feature}/View/{Feature}ListView.swift
import SwiftUI

struct {Feature}ListView: View {
    let viewModel: {Feature}ViewModel
    
    var body: some View {
        Group {
            if viewModel.isLoading {
                LoadingView()
            } else if viewModel.items.isEmpty {
                EmptyStateView(
                    icon: "doc",
                    message: "No items found",
                    actionTitle: "Refresh"
                ) {
                    Task { await viewModel.fetch() }
                }
            } else {
                itemList
            }
        }
    }
    
    private var itemList: some View {
        List(viewModel.items) { item in
            {Feature}Row(item: item)
                .swipeActions(edge: .trailing) {
                    Button(role: .destructive) {
                        Task { await viewModel.delete(item) }
                    } label: {
                        Label("Delete", systemImage: "trash")
                    }
                }
        }
        .refreshable {
            await viewModel.fetch()
        }
    }
}

#Preview {
    {Feature}ListView(viewModel: .mock())
}

#Preview("Empty") {
    {Feature}ListView(viewModel: .mock(items: []))
}

#Preview("Loading") {
    {Feature}ListView(viewModel: .mock(isLoading: true))
}
```

---

## Component Template

```swift
// Features/{Feature}/View/{Feature}Row.swift
import SwiftUI

struct {Feature}Row: View {
    let item: {Feature}Model
    
    var body: some View {
        HStack(spacing: AppSpacing.md) {
            VStack(alignment: .leading, spacing: AppSpacing.xs) {
                Text(item.name)
                    .font(.headline)
                
                Text(item.subtitle)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
            }
            
            Spacer()
        }
        .padding(.vertical, AppSpacing.xs)
    }
}

#Preview {
    List {
        {Feature}Row(item: .stub)
    }
}
```

---

## Repository Protocol Template

```swift
// Features/{Feature}/Repository/{Feature}Repository.swift
import Foundation

protocol {Feature}Repository {
    func getAll() async -> Result<[{Feature}Model], AppError>
    func get(id: String) async -> Result<{Feature}Model, AppError>
    func create(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError>
    func update(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError>
    func delete(id: String) async -> Result<Void, AppError>
}
```

---

## Repository Implementation Template

```swift
// Features/{Feature}/Repository/{Feature}RepositoryImpl.swift
import Foundation

final class {Feature}RepositoryImpl: {Feature}Repository {
    private let networkService: NetworkService
    
    init(networkService: NetworkService) {
        self.networkService = networkService
    }
    
    func getAll() async -> Result<[{Feature}Model], AppError> {
        await networkService.request(endpoint: .{feature}List)
    }
    
    func get(id: String) async -> Result<{Feature}Model, AppError> {
        await networkService.request(endpoint: .{feature}Detail(id: id))
    }
    
    func create(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError> {
        await networkService.request(endpoint: .create{Feature}(body: item))
    }
    
    func update(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError> {
        await networkService.request(endpoint: .update{Feature}(id: item.id, body: item))
    }
    
    func delete(id: String) async -> Result<Void, AppError> {
        await networkService.request(endpoint: .delete{Feature}(id: id))
    }
}
```

---

## Test Suite Template

```swift
// Tests/{Feature}ViewModelTests.swift
import Testing
@testable import ProjectName

@Suite("{Feature}ViewModel Tests")
struct {Feature}ViewModelTests {
    
    @Test("Fetches items successfully")
    func fetch_success() async {
        let mockRepo = Stub{Feature}Repository(
            getAllResult: .success({Feature}Model.stubs)
        )
        let viewModel = {Feature}ViewModel(repository: mockRepo)
        
        await viewModel.fetch()
        
        #expect(viewModel.items.count == 3)
        #expect(viewModel.isLoading == false)
        #expect(viewModel.errorMessage == nil)
    }
    
    @Test("Sets error message on failure")
    func fetch_failure() async {
        let mockRepo = Stub{Feature}Repository(
            getAllResult: .failure(.network(.noConnection))
        )
        let viewModel = {Feature}ViewModel(repository: mockRepo)
        
        await viewModel.fetch()
        
        #expect(viewModel.items.isEmpty)
        #expect(viewModel.errorMessage == "No internet connection.")
    }
    
    @Test("Deletes item from list")
    func delete_removesFromList() async {
        let mockRepo = Stub{Feature}Repository(
            getAllResult: .success({Feature}Model.stubs),
            deleteResult: .success(())
        )
        let viewModel = {Feature}ViewModel(repository: mockRepo)
        await viewModel.fetch()
        
        let target = viewModel.items[0]
        await viewModel.delete(target)
        
        #expect(!viewModel.items.contains(target))
    }
}

struct Stub{Feature}Repository: {Feature}Repository {
    var getAllResult: Result<[{Feature}Model], AppError> = .success([])
    var getResult: Result<{Feature}Model, AppError> = .success(.stub)
    var createResult: Result<{Feature}Model, AppError> = .success(.stub)
    var deleteResult: Result<Void, AppError> = .success(())
    
    func getAll() async -> Result<[{Feature}Model], AppError> { getAllResult }
    func get(id: String) async -> Result<{Feature}Model, AppError> { getResult }
    func create(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError> { createResult }
    func update(_ item: {Feature}Model) async -> Result<{Feature}Model, AppError> { createResult }
    func delete(id: String) async -> Result<Void, AppError> { deleteResult }
}
```
