# Copilot Instructions — iOS SwiftUI MVVM

These rules are **non-negotiable**. Read them BEFORE generating any Swift/SwiftUI code.

---

## STOP — Critical Rules (Check Before Every File)

### 1. Models First, Always

- Every feature MUST have `{Feature}Model.swift` + `{Feature}ModelStub.swift` BEFORE any view code is written
- Components accept **model structs** — NEVER decomposed primitives (`String`, `Int`, `URL?`) as separate parameters
- If a model doesn't exist yet — **stop and create it first**

```swift
// ❌ FORBIDDEN
struct HomeItemRow: View {
    let title: String
    let subtitle: String
    let imageURL: URL?
}

// ✅ REQUIRED
struct HomeItemRow: View {
    let item: HomeItemModel
}
```

### 2. Stubs Are the ONLY Preview Data Source

- `#Preview` blocks use `ViewModelStub.stub()` or `ModelStub.stub` — NOTHING ELSE
- NEVER pass hardcoded strings, numbers, or literal values as preview parameters
- Before writing ANY `#Preview`, verify `{Feature}ModelStub.swift` exists

```swift
// ❌ FORBIDDEN — inline data
#Preview {
    HomeScreen(title: "Welcome", userName: "John", itemCount: 5)
}
#Preview {
    HomeItemRow(title: "Hello", subtitle: "World", imageURL: nil)
}

// ✅ REQUIRED — stub data only
#Preview {
    HomeScreen(viewModel: .stub())
}
#Preview {
    HomeItemRow(item: .stub)
}
```

### 3. Decompose Screens Into Components — UPFRONT

- A Screen's `body` must be **≤50 lines** — it orchestrates, it does NOT render UI directly
- Every distinct UI section (header, card, row, list, banner) is its own struct in a **separate file**
- Each component file has its own `#Preview` with stub data
- DO NOT write a monolithic screen and refactor later — decompose DURING initial generation

```swift
// ❌ FORBIDDEN — monolithic screen
struct HomeScreen: View {
    var body: some View {
        ScrollView {
            // 200+ lines of inline UI...
        }
    }
}

// ✅ REQUIRED — screen orchestrates components
struct HomeScreen: View {
    @State private var viewModel: HomeViewModel

    var body: some View {
        ScrollView {
            HomeHeaderView(user: viewModel.user)
            HomeFeaturedCard(item: viewModel.featuredItem)
            HomeRecentList(items: viewModel.recentItems)
        }
        .task { await viewModel.fetch() }
    }
}
```

### 4. Centralized Strings — No Hardcoded Text in Views

- All user-facing strings use `LocalizedStringKey` from `AppStrings` or `Strings{Feature}.swift`
- NEVER write `Text("Some hardcoded string")` in any view

```swift
// ❌ FORBIDDEN
Text("No products found")
Text("Welcome back!")

// ✅ REQUIRED
Text(AppStrings.Product.emptyState)
Text(AppStrings.Home.welcomeBack)
```

---

## Feature Generation Order

When creating a new feature, generate files in THIS order:

1. `Features/{Feature}/Model/{Feature}Model.swift` — data shape
2. `Features/{Feature}/Model/{Feature}ModelStub.swift` — stub + edge cases
3. `Features/{Feature}/Repository/{Feature}Repository.swift` — protocol
4. `Features/{Feature}/Repository/{Feature}RepositoryImpl.swift` — implementation
5. `Features/{Feature}/ViewModel/{Feature}ViewModel.swift` — business logic
6. `Features/{Feature}/ViewModel/{Feature}ViewModelStub.swift` — preview stub
7. `Features/{Feature}/View/{Feature}Screen.swift` — thin orchestrator (≤50 lines body)
8. `Features/{Feature}/View/{Feature}HeaderView.swift` — extracted components
9. `Features/{Feature}/View/{Feature}Row.swift` — extracted components
10. Add string keys to `AppStrings` or `Strings{Feature}.swift`

**Never skip steps. Never combine files. Never write views before models exist.**

---

## View Rules

| Rule | Enforcement |
|------|-------------|
| Screen body ≤50 lines | Extract every distinct section to its own file |
| Components accept models | Never raw `String`/`Int`/`URL?` parameters |
| Every component has `#Preview` | Using `ModelStub.stub` — no exceptions |
| No inline preview data | Only `.stub` / `.stubs` / `.stub()` |
| No hardcoded strings | `AppStrings` or `Strings{Feature}` only |
| `.task { }` for async | Never `onAppear` with `Task { }` |
| `AppSpacing` constants | No magic numbers for spacing |
| `AppRadius` constants | No raw corner radius values |

---

## ViewModel Rules

| Rule | Enforcement |
|------|-------------|
| `@Observable @MainActor` | Always — no `ObservableObject`, no `@Published` |
| Never import SwiftUI | Only `Foundation` and domain types |
| Repository via init | Protocol-typed for testability |
| All methods `async` | No callbacks, no Combine |
| Companion stub file | `{Feature}ViewModelStub.swift` with `static func stub(...)` |

---

## Model Rules

| Rule | Enforcement |
|------|-------------|
| `Codable + Identifiable + Hashable` | Every model struct |
| Properties are `let` | Unless mutation is explicitly needed |
| Companion stub file | `{Feature}ModelStub.swift` with `.stub`, `.stubs`, edge variants |
| No logic in models | Pure data containers only |
| Components use model types | Never decomposed primitives |

---

## Architecture Boundaries

```
View → ViewModel → Repository → NetworkService
  ↓         ↓            ↓
SwiftUI   Foundation   Foundation
only      only         only
```

- Views NEVER call NetworkService or Repository directly
- ViewModels NEVER import SwiftUI
- Repositories return `Result<T, AppError>` — never throw
- Each layer depends ONLY on the layer below

---

## Pre-Commit Self-Check

Before considering any feature complete, verify:

- [ ] Every view file has `#Preview` blocks (default, loading, empty, error, edge case)
- [ ] All previews use stub data — zero inline literals
- [ ] Screen body is ≤50 lines
- [ ] All components are in separate files with own previews
- [ ] Model + ModelStub exist with edge-case variants
- [ ] ViewModel + ViewModelStub exist
- [ ] No hardcoded strings in any view
- [ ] `AppSpacing` / `AppRadius` used — no magic numbers
- [ ] Repository has protocol + impl separation
- [ ] No `import SwiftUI` in ViewModels or Repositories
