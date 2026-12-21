---
name: ProvideDefaultPlatformTextContextMenuProviders
repository: compose/foundation
source: androidMain/androidx/compose/foundation/text/contextmenu/internal/PlatformDefaultTextContextMenuProviders.android.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.43
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input documentation
  - input naming
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ProvideDefaultPlatformTextContextMenuProviders

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProvideDefaultPlatformTextContextMenuProviders
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["ProvideDefaultPlatformTextContextMenuProviders"]{1.0000, 0.8000, 0.0000, 0.5714, 0.8333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, content. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ProvideBothDefaultProviders"] --> c["ProvideDefaultPlatformTextContextMenuProviders"]
  p1["ProvideDefaultTextContextMenuDropdown"] --> c
  p2["ProvidePlatformTextContextMenuToolbar"] --> c
  c --> u0["CommonContextMenuArea"]
```

**Components built on ProvideDefaultPlatformTextContextMenuProviders**

- [CommonContextMenuArea](foundation-commoncontextmenuarea.md)

## Similarity

```mermaid
quadrantChart
    title ProvideDefaultPlatformTextContextMenuProviders
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProvideDefaultPlatformTextContextMenuProviders: [0.93, 0.50] radius: 8, color: #1a7f37
    CommonContextMenuArea: [0.38, 0.43]
    ContextMenuArea: [0.38, 0.45]
    ProvideDefaultTextContextMenuDropdown: [0.34, 0.45]
    DropdownMenu: [0.33, 0.47]
    ExposedDropdownMenu: [0.33, 0.57]
    ContextMenuColumn: [0.29, 0.43]
    ContextMenuColumnBuilder: [0.29, 0.49]
    DefaultTextContextMenuDropdown: [0.29, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommonContextMenuArea](foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll, appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ContextMenuArea](foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ProvideDefaultTextContextMenuDropdown](foundation-providedefaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 72.2 | Both can scroll, appear elsewhere on the page and show content, and have room for content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DropdownMenu](../compose-material3/material3-dropdownmenu.md) | material3 | Jetpack Compose | 73.9 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ExposedDropdownMenu](../compose-material3/material3-exposeddropdownmenu.md) | material3 | Jetpack Compose | 79.9 | Both can scroll, appear elsewhere on the page, appear only sometimes and show content. | Not found in either: what it is for. |
| [ContextMenuColumn](foundation-contextmenucolumn.md) | foundation | Jetpack Compose | 71.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ContextMenuColumnBuilder](foundation-contextmenucolumnbuilder.md) | foundation | Jetpack Compose | 74.8 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [DefaultTextContextMenuDropdown](foundation-defaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 73.4 | Both can scroll, appear elsewhere on the page and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
