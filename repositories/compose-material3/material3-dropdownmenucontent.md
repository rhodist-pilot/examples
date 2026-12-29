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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: modifier, expandedState, transformOriginState, scrollState, shape, containerColor, tonalElevation, shadowElevation, border, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Right-to-left layout.** The layout has 2 styles fixed to left or right, which won't flip for languages such as Arabic. Use start and end instead of left and right. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 342 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
