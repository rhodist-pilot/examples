---
name: AllComponentsShowcase
repository: rhodist-pilot/spark-android
source: catalog/src/main/kotlin/com/adevinta/spark/catalog/BenchmarkActivity.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 50.16
findings:
  - component description
  - composed content
  - defined annotations
  - edge case coverage
  - element access
  - few runtime dependencies
  - no debug output
  - simple functions
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AllComponentsShowcase

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AllComponentsShowcase
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["AllComponentsShowcase"]{0.0000, 1.0000, 0.5000, 0.1000, 0.0000, 0.4286, 0.7958, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Accessibility

- **Accessibility attributes.** Some accessibility attributes don't exist, so screen readers ignore them. Remove them, or replace them with ones the platform defines. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title AllComponentsShowcase
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AllComponentsShowcase: [0.93, 0.50] radius: 8, color: #1a7f37
    PrimaryScrollableTabRow: [0.29, 0.88]
    ScrollableTabRowImpl: [0.29, 0.73]
    SecondaryScrollableTabRow: [0.29, 0.88]
    ForwardBubbleList: [0.26, 0.78]
    DropdownMenuContent: [0.24, 0.88]
    Src: [0.24, 0.97]
    Header: [0.22, 0.82]
    ListyWithForwardRef: [0.22, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PrimaryScrollableTabRow](../compose-material3/material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll. | Only PrimaryScrollableTabRow can show content. Not found in either: what it is for. |
| [ScrollableTabRowImpl](../compose-material3/material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll. | Only ScrollableTabRowImpl can show content. Not found in either: what it is for. |
| [SecondaryScrollableTabRow](../compose-material3/material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll. | Only SecondaryScrollableTabRow can show content. Not found in either: what it is for. |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll. | Only ForwardBubbleList can appear only sometimes and show content. Not found in either: what it is for. |
| [DropdownMenuContent](../compose-material3/material3-dropdownmenucontent.md) | material3 | Jetpack Compose | 73.1 | Both can scroll. | Only DropdownMenuContent can show content. Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-x-scroll-src-index-src.md) | vueuc | Vue | 80.8 | Both can scroll. | Only Src can show content. Not found in either: what it is for. |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll. | Only Header can appear only sometimes, and has a row group in a table and a row in a row group. Not found in this one: what it is for. |
| [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) | @rc-component/listy | React | 66.4 | Both can scroll. | Only ListyWithForwardRef can appear only sometimes and show content. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
