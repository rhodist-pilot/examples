---
name: SecondaryScrollableTabRow
repository: compose/material3
source: commonMain/androidx/compose/material3/TabRow.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 72.94
findings:
  - component description
  - error containment
  - few runtime dependencies
  - few todos
  - input naming
  - loading state handling
  - locale aware formatting
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SecondaryScrollableTabRow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SecondaryScrollableTabRow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SecondaryScrollableTabRow"]{1.0000, 0.8333, 0.5714, 0.5477, 0.7167, 1.0000, 0.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **File size.** The component is 927 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 4 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: indicator (slot), divider (slot), tabs (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ScrollableTabRowImpl"] --> c["SecondaryScrollableTabRow"]
```

## Similarity

```mermaid
quadrantChart
    title SecondaryScrollableTabRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SecondaryScrollableTabRow: [0.93, 0.50] radius: 8, color: #1a7f37
    PrimaryScrollableTabRow: [0.35, 0.50]
    ScrollableTabRowImpl: [0.35, 0.35]
    AllComponentsShowcase: [0.29, 0.12]
    ForwardBubbleList: [0.26, 0.40]
    DropdownMenuContent: [0.25, 0.50]
    Src: [0.25, 0.63]
    ProvideDefaultTextContextMenuDropdown: [0.24, 0.49]
    CommonContextMenuArea: [0.23, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PrimaryScrollableTabRow](material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content, and have room for content. | Not found in either: what it is for. |
| [ScrollableTabRowImpl](material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content, and have room for content. | Not found in either: what it is for. |
| [AllComponentsShowcase](../rhodist-pilot-spark-android/catalog-allcomponentsshowcase.md) | catalog | Jetpack Compose | 50.2 | Both can scroll. | Only this one can show content. Not found in either: what it is for. |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll and show content. | Only ForwardBubbleList can appear only sometimes. Not found in either: what it is for. |
| [DropdownMenuContent](material3-dropdownmenucontent.md) | material3 | Jetpack Compose | 73.1 | Both can scroll and show content. | Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-x-scroll-src-index-src.md) | vueuc | Vue | 80.8 | Both can scroll and show content. | Not found in either: what it is for. |
| [ProvideDefaultTextContextMenuDropdown](../compose-foundation/foundation-providedefaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 72.2 | Both can scroll and show content, and have room for content. | Only ProvideDefaultTextContextMenuDropdown can appear elsewhere on the page. Not found in either: what it is for. |
| [CommonContextMenuArea](../compose-foundation/foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll and show content, and have room for content. | Only CommonContextMenuArea can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
