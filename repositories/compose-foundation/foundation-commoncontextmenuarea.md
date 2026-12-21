---
name: CommonContextMenuArea
repository: compose/foundation
source: commonMain/androidx/compose/foundation/text/CommonContextMenuArea.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 71.45
findings:
  - component description
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - input naming
  - loading state handling
  - style overrides
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# CommonContextMenuArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommonContextMenuArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CommonContextMenuArea"]{1.0000, 1.0000, 0.6000, 0.0000, 0.5714, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: manager, content. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ContextMenuArea · not audited"] --> c["CommonContextMenuArea"]
  p1["ProvideDefaultPlatformTextContextMenuProviders"] --> c
  c --> u0["ContextMenuArea · foundation"]
```

**Components built on CommonContextMenuArea**

- [ContextMenuArea · foundation](foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md)

## Similarity

```mermaid
quadrantChart
    title CommonContextMenuArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommonContextMenuArea: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuArea: [0.38, 0.52]
    ProvideDefaultPlatformTextContextMenuProviders: [0.38, 0.57]
    ProvideDefaultTextContextMenuDropdown: [0.34, 0.51]
    DropdownMenu: [0.33, 0.54]
    ExposedDropdownMenu: [0.33, 0.64]
    ContextMenuColumn: [0.29, 0.50]
    ContextMenuColumnBuilder: [0.29, 0.56]
    DefaultTextContextMenuDropdown: [0.29, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuArea](foundation-compose-foundation-text-contextmenu-android-01a20995-contextmenuarea.md) | foundation | Jetpack Compose | 72.6 | Both can scroll, appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ProvideDefaultPlatformTextContextMenuProviders](foundation-providedefaultplatformtextcontextmenuproviders.md) | foundation | Jetpack Compose | 75.4 | Both can scroll, appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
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
