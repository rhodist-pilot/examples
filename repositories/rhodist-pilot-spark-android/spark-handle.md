---
name: Handle
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/slider/Slider.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 68.88
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - locale aware formatting
  - small files
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Handle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Handle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Handle"]{1.0000, 0.8000, 0.3750, 0.8600, 0.0000, 0.9575, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: intent, interactionSource, enabled, handleSize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 453 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["LaunchedEffect"] --> c["Handle"]
```

## Similarity

```mermaid
quadrantChart
    title Handle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Handle: [0.93, 0.50] radius: 8, color: #1a7f37
    VerticalDragHandle: [0.26, 0.83]
    NzSubmenuNoneInlineChild: [0.26, 0.63]
    Toaster: [0.23, 0.46]
    NzDropdownMenu: [0.20, 0.60]
    ScrollBar: [0.18, 0.50]
    Countdown: [0.18, 0.55]
    NzMessage: [0.18, 0.57]
    NzMessageContainer: [0.18, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [VerticalDragHandle](../compose-material3/material3-verticaldraghandle.md) | material3 | Jetpack Compose | 88.5 | Both can react to hover. | Not found in either: what it is for. |
| [NzSubmenuNoneInlineChild](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) | ng-zorro-antd | Angular | 76.4 | Both can react to hover. | Only NzSubmenuNoneInlineChild can show content. Not found in either: what it is for. |
| [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) | react-hot-toast | React | 66.5 | Both can react to hover. | Only Toaster can appear only sometimes and show content. Not found in either: what it is for. |
| [NzDropdownMenu](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) | ng-zorro-antd | Angular | 75.1 | Both can react to hover. | Only NzDropdownMenu can appear only sometimes and show content. Not found in either: what it is for. |
| [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) | @rc-component/virtual-list | React | 68.7 | Both can react to hover. | Only ScrollBar can be pressed. Not found in either: what it is for. |
| [Countdown](../rhodist-pilot-ant-design/antd-countdown.md) | antd | React | 72.2 | Both can react to hover. | Only Countdown can appear only sometimes, has text that can show content, and has a list item in a list. Not found in either: what it is for. |
| [NzMessage](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessage.md) | ng-zorro-antd | Angular | 73.0 | Both can react to hover. | Only NzMessage can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [NzMessageContainer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) | ng-zorro-antd | Angular | 66.5 | Both can react to hover. | Only NzMessageContainer can appear only sometimes, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
