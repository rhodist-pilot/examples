---
name: RepeatableIconButton
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/RepeatableIconButton.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 75.76
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - IconButton
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RepeatableIconButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RepeatableIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RepeatableIconButton"]{1.0000, 1.0000, 0.9286, 0.0714, 0.8923, 0.0000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: sparkIcon, contentDescription, enabled, colors, shape, onClick, modifier, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["RepeatOnLongPress"] --> c["RepeatableIconButton"]
  c --> u0["SparkNudger"]
```

**Components built on RepeatableIconButton**

- [SparkNudger](spark-sparknudger.md)

## Similarity

```mermaid
quadrantChart
    title RepeatableIconButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RepeatableIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButton: [0.76, 0.27]
    ButtonContainerView: [0.64, 0.57]
    ChipOutlined: [0.64, 0.65]
    ChipTinted: [0.64, 0.65]
    CopyCodeButton: [0.62, 0.36]
    ColorClear: [0.60, 0.31]
    IconButtonView: [0.59, 0.38]
    NzModalClose: [0.58, 0.60]
```

The most similar is IconButton. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButton](../rhodist-pilot-acme-design-system/acme-react-iconbutton.md) | @acme/react | React | 62.0 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only IconButton has a button that can show content. |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can carry a label. |
| [ChipOutlined](spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can carry a label. |
| [ChipTinted](spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can carry a label. |
| [CopyCodeButton](../rhodist-pilot-bits-ui/docs-copycodebutton.md) | docs | Svelte | 67.1 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has a button that can be disabled. Only CopyCodeButton can appear only sometimes. |
| [ColorClear](../rhodist-pilot-ant-design/antd-colorclear.md) | antd | React | 64.2 | Both are buttons. Both have a button that can carry a label, be disabled and be pressed. | Only ColorClear has a button that can respond to keys and take focus. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one has a button that can carry a label. Only IconButtonView can appear only sometimes, and has room for content. |
| [NzModalClose](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) | ng-zorro-antd | Angular | 81.6 | Both are buttons. Both have a button that can carry a label and be pressed. | Only this one has a button that can be disabled. Only NzModalClose has text in a button. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
