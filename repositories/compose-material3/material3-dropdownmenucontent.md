---
name: DropdownMenuContent
repository: compose/material3
source: commonMain/androidx/compose/material3/Menu.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 73.12
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - locale aware formatting
  - rtl layout awareness
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# DropdownMenuContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DropdownMenuContent"]{1.0000, 0.8000, 0.0000, 0.4286, 0.9383, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, expandedState, transformOriginState, scrollState, shape, containerColor, tonalElevation, shadowElevation, border, content. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Right-to-left layout.** Replace the 2 physical directional properties with logical equivalents (inline-start, inline-end), which follow text direction automatically. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 342 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["DropdownMenuContent"] --> u0["DropdownMenu"]
  c --> u1["ExposedDropdownMenu"]
```

**Components built on DropdownMenuContent**

- [DropdownMenu](material3-dropdownmenu.md)
- [ExposedDropdownMenu](material3-exposeddropdownmenu.md)

## Similarity

```mermaid
quadrantChart
    title DropdownMenuContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuContent: [0.93, 0.50] radius: 8, color: #1a7f37
    PrimaryScrollableTabRow: [0.25, 0.50]
    ScrollableTabRowImpl: [0.25, 0.34]
    SecondaryScrollableTabRow: [0.25, 0.50]
    AllComponentsShowcase: [0.24, 0.12]
    ForwardBubbleList: [0.23, 0.40]
    NzTableInnerScroll: [0.23, 0.36]
    Src: [0.22, 0.63]
    Header: [0.20, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PrimaryScrollableTabRow](material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Not found in either: what it is for. |
| [ScrollableTabRowImpl](material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content. | Not found in either: what it is for. |
| [SecondaryScrollableTabRow](material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Not found in either: what it is for. |
| [AllComponentsShowcase](../rhodist-pilot-spark-android/catalog-allcomponentsshowcase.md) | catalog | Jetpack Compose | 50.2 | Both can scroll. | Only this one can show content. Not found in either: what it is for. |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll and show content. | Only ForwardBubbleList can appear only sometimes. Not found in either: what it is for. |
| [NzTableInnerScroll](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerscroll.md) | ng-zorro-antd | Angular | 65.0 | Both can scroll and show content. | Only NzTableInnerScroll can appear only sometimes, and has a row group in a table. Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-x-scroll-src-index-src.md) | vueuc | Vue | 80.8 | Both can scroll and show content. | Not found in either: what it is for. |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll and show content. | Only Header can appear only sometimes, and has a row group in a table and a row in a row group. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
