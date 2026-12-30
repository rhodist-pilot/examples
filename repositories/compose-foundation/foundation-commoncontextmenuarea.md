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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: manager, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
