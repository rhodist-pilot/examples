---
name: ScrollableTabRowImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/TabRow.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 63.72
findings:
  - component description
  - error containment
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ScrollableTabRowImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollableTabRowImpl
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ScrollableTabRowImpl"]{1.0000, 0.8000, 0.0000, 0.4286, 0.7167, 1.0000, 0.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: selectedTabIndex, modifier, containerColor, contentColor, edgePadding, minTabWidth, scrollState, indicator, divider, tabs. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **File size.** The component is 927 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 4 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 14 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: indicator (slot), divider (slot), tabs (slot). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["ScrollableTabRowImpl"] --> u0["PrimaryScrollableTabRow"]
  c --> u1["SecondaryScrollableTabRow"]
```

**Components built on ScrollableTabRowImpl**

- [PrimaryScrollableTabRow](material3-primaryscrollabletabrow.md)
- [SecondaryScrollableTabRow](material3-secondaryscrollabletabrow.md)

## Similarity

```mermaid
quadrantChart
    title ScrollableTabRowImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollableTabRowImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    PrimaryScrollableTabRow: [0.35, 0.65]
    SecondaryScrollableTabRow: [0.35, 0.65]
    AllComponentsShowcase: [0.29, 0.27]
    ForwardBubbleList: [0.26, 0.56]
    DropdownMenuContent: [0.25, 0.66]
    Src: [0.25, 0.78]
    ProvideDefaultTextContextMenuDropdown: [0.24, 0.64]
    CommonContextMenuArea: [0.23, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PrimaryScrollableTabRow](material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content, and have room for content. | Not found in either: what it is for. |
| [SecondaryScrollableTabRow](material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content, and have room for content. | Not found in either: what it is for. |
| [AllComponentsShowcase](../rhodist-pilot-spark-android/catalog-allcomponentsshowcase.md) | catalog | Jetpack Compose | 50.2 | Both can scroll. | Only this one can show content. Not found in either: what it is for. |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll and show content. | Only ForwardBubbleList can appear only sometimes. Not found in either: what it is for. |
| [DropdownMenuContent](material3-dropdownmenucontent.md) | material3 | Jetpack Compose | 73.1 | Both can scroll and show content. | Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-x-scroll-src-index-src.md) | vueuc | Vue | 80.8 | Both can scroll and show content. | Not found in either: what it is for. |
| [ProvideDefaultTextContextMenuDropdown](../compose-foundation/foundation-providedefaulttextcontextmenudropdown.md) | foundation | Jetpack Compose | 72.2 | Both can scroll and show content, and have room for content. | Only ProvideDefaultTextContextMenuDropdown can appear elsewhere on the page. Not found in either: what it is for. |
| [CommonContextMenuArea](../compose-foundation/foundation-commoncontextmenuarea.md) | foundation | Jetpack Compose | 71.5 | Both can scroll and show content, and have room for content. | Only CommonContextMenuArea can appear elsewhere on the page and appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
