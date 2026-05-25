# Checklist — iOS SwiftUI MVVM

Verify before submitting any iOS/SwiftUI code.

---

## Architecture
- [ ] Feature has all four layers: Model / View / ViewModel / Repository
- [ ] ViewModel does not import SwiftUI
- [ ] View does not call NetworkService directly
- [ ] Repository returns `Result<T, AppError>` — not throwing
- [ ] ViewModel receives Repository via init (protocol-typed)
- [ ] App has SplashScreen with auth gate (splash → auth check → main or login)
- [ ] Each tab in MainTabView has its own NavigationStack
- [ ] Environment config uses `AppConfig` — no hard-coded base URLs

## Models
- [ ] Conforms to `Codable` + `Identifiable` + `Hashable`
- [ ] Has companion `{Feature}ModelStub.swift` with `static var stub` and `static var stubs`
- [ ] Stubs include edge-case variants: `stubLongText`, `stubNilOptionals`, `stubEmpty`
- [ ] Stubs wrapped in `#if DEBUG`
- [ ] Uses `CodingKeys` for non-matching API field names
- [ ] All properties `let` unless mutation required — struct is implicitly `Sendable`

## ViewModels
- [ ] Uses `@Observable @MainActor`
- [ ] Does not import SwiftUI — only `Foundation`
- [ ] Has companion `{Feature}ViewModelStub.swift` with `static func mock()`
- [ ] Stub includes `MockRepository` that returns stubs
- [ ] All data methods are `async`
- [ ] Handles both success and failure from Result
- [ ] Exposes `errorMessage` for error display

## Views
- [ ] Screen owns ViewModel via `@State`
- [ ] View receives data — no lifecycle logic
- [ ] Every view file has `#Preview` with stub/mock data
- [ ] Multiple previews for different states (loading, error, empty, data, edge case)
- [ ] Uses `.task { }` for async work — not `onAppear` with Task
- [ ] Uses `AppSpacing` constants — no magic numbers
- [ ] Uses `AppRadius` constants — no raw corner radius values
- [ ] Uses custom ViewModifiers via extensions for repeated patterns

## Naming
- [ ] Files: PascalCase — `ProductModel.swift`, `ProductViewModel.swift`
- [ ] Stubs: `{Feature}ModelStub.swift` — no `+` in filename
- [ ] Extensions: `TypePurpose.swift` in `Core/Extensions/` — no `+` in filename
- [ ] Protocols: Noun without prefix — `ProductRepository`, `NetworkService`
- [ ] Implementations: `{Protocol}Impl` — `ProductRepositoryImpl`, `NetworkServiceImpl`

## Error Handling
- [ ] No silent failures
- [ ] All errors surface to user via ViewModel's `errorMessage`
- [ ] Network errors are human-readable
- [ ] Loading states cleaned up with `defer`

## Testing
- [ ] ViewModel has corresponding test suite
- [ ] Tests cover success and failure paths
- [ ] Uses Swift Testing (`@Test`, `#expect`, `#require`)
- [ ] Mock repositories via protocol conformance
- [ ] Uses `Model.stub` / `.stubs` for test data

## Concurrency & Performance
- [ ] ViewModels annotated `@MainActor`
- [ ] Repository `final class` marked `Sendable` (or confirmed safe)
- [ ] No `@unchecked Sendable` without documented justification
- [ ] Tokens stored in Keychain — never UserDefaults
- [ ] Large lists use `LazyVStack` / `List` — not eager `VStack`
- [ ] Network images use caching library for production (Kingfisher/Nuke)
- [ ] Task cancellation handled for ongoing/repeating work (search, polling)
- [ ] iPad / `.regular` size class tested — screens adapt with `NavigationSplitView`
- [ ] Imports organised: Foundation/SwiftUI → third-party → project modules

## Liquid Glass & Design (iOS 26)
- [ ] Standard components used (NavigationStack, TabView, toolbars) — auto-adopt glass
- [ ] No custom toolbar/tab bar backgrounds overriding system glass
- [ ] `.glassEffect()` used sparingly — only on key custom functional elements
- [ ] Glass not applied in content layer (lists, cards, etc.)
- [ ] Glass elements not stacked/overcrowded on each other
- [ ] Multiple glass effects wrapped in `GlassEffectContainer` for performance
- [ ] `.buttonStyle(.glass)` or `.glassProminent` used instead of custom glass on buttons
- [ ] Tested with Reduce Transparency and Increase Contrast settings
- [ ] Section headers use title-style capitalization (not all caps)
- [ ] SF Symbols used as primary icon system

## Accessibility (WCAG AA)
- [ ] All interactive elements have `.accessibilityLabel`
- [ ] Non-obvious actions have `.accessibilityHint`
- [ ] Decorative images use `.accessibilityHidden(true)`
- [ ] Touch targets are minimum 44×44pt
- [ ] No fixed font sizes — Dynamic Type supported throughout
- [ ] No colour-only meaning — icons/labels always paired with colour
- [ ] Contrast meets 4.5:1 (body) / 3:1 (large text, UI components)
- [ ] Tested with VoiceOver, largest Dynamic Type, Reduce Motion

## Localisation
- [ ] No hardcoded user-facing strings in views
- [ ] String keys defined in `AppStrings.swift` or `Strings{Feature}.swift`
- [ ] All keys have entries in `Localizable.xcstrings` with English values
- [ ] No string concatenation — uses interpolation or String Catalog plurals
- [ ] ViewModel uses `String(localized:)` for error messages

## Component Decomposition
- [ ] No view body exceeds ~150 lines without extraction
- [ ] Shared components in `Core/Components/` — not duplicated across features
- [ ] Feature components are flat files in `View/` — no nested `Components/` subfolder
- [ ] Every extracted component has its own `#Preview` with stub data
- [ ] Inline private structs are <20 lines with no `@State`
