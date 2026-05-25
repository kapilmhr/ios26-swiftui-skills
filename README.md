# iOS SwiftUI MVVM Skill

A skill/plugin that teaches AI assistants iOS development best practices — Swift, SwiftUI, scope-based MVVM architecture, @Observable, async/await, NavigationStack, and production app patterns.

## What's Included

| File | Purpose |
|------|---------|
| `skills/ios/SKILL.md` | Core skill — architecture rules, naming conventions, state management, component decomposition |
| `skills/ios/references/architecture-examples.md` | Full working code examples for every layer |
| `skills/ios/references/mvvm-templates.md` | Copy-paste scaffolding templates with `{Feature}` placeholders |
| `skills/ios/references/routing-and-networking.md` | Navigation + NetworkService implementation |
| `skills/ios/references/checklist.md` | Pre-submission verification checklist |
| `docs/overview.md` | Architecture philosophy deep-dive with data flow diagrams |
| `copilot-instructions.md` | VS Code Copilot auto-loaded rules (derived from the skill) |

## Installation

### Claude Code

```
/plugin install github:kapilmhr/ios26-swiftui-skills
```

### VS Code (GitHub Copilot)

Add this skill to your project by referencing it in your workspace settings, or clone into your skills directory:

```bash
git clone https://github.com/kapilmhr/ios26-swiftui-skills.git
```

The `copilot-instructions.md` at root auto-loads when this repo is your workspace. The skill in `skills/ios/SKILL.md` activates on any iOS/SwiftUI task.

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

## Covers

- Swift & SwiftUI conventions (iOS 26+)
- Scope-based MVVM architecture
- `@Observable` + `@MainActor` state management
- Model → ViewModel → View → Repository layering
- Component decomposition rules
- NetworkService & routing patterns
- Testing with Swift Testing framework
- Accessibility, localisation, theming
- Liquid Glass design patterns

## Updating

### Claude Code

```
/plugin update ios26-swiftui-skills
```

### VS Code

Pull the latest:

```bash
cd path/to/ios26-swiftui-skills && git pull
```

## License

MIT
