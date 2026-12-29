---
name: TextFieldSideView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Components/Components/TextField/Common/View/TextFieldSideView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 74.49
findings:
  - component description
  - composed content
  - edge case coverage
  - image name
  - input documentation
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TextFieldSideView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextFieldSideView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TextFieldSideView"]{0.0000, 1.0000, 1.0000, 0.2857, 0.9200, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: isAddon, side, sideViewContent, theme. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ButtonView"] --> c["TextFieldSideView"]
```

## Similarity

```mermaid
quadrantChart
    title TextFieldSideView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextFieldSideView: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseSparkButton: [0.60, 0.66]
    TextFieldIconButton: [0.60, 0.72]
    ButtonContrast: [0.59, 0.77]
    ButtonFilled: [0.59, 0.81]
    ButtonGhost: [0.59, 0.81]
    ButtonIntentScenario: [0.59, 0.27]
    ButtonLoadingScenario: [0.59, 0.27]
    ButtonOutlined: [0.59, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseSparkButton](../rhodist-pilot-spark-android/spark-basesparkbutton.md) | spark | Jetpack Compose | 84.1 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and room for content. Only BaseSparkButton has an image that can carry a label, and has a progress bar in a button and an image in a button. |
| [TextFieldIconButton](../rhodist-pilot-spark-android/spark-textfieldiconbutton.md) | spark | Jetpack Compose | 87.6 | Both are buttons. Both have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page and appear only sometimes, and has text. Only TextFieldIconButton has an image that can carry a label, and has an image in a button. |
| [ButtonContrast](../rhodist-pilot-spark-android/spark-buttoncontrast.md) | spark | Jetpack Compose | 90.8 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and an image. Only ButtonContrast has an image that can carry a label, and has a progress bar in a button and an image in a button. |
| [ButtonFilled](../rhodist-pilot-spark-android/spark-buttonfilled.md) | spark | Jetpack Compose | 93.3 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and an image. Only ButtonFilled has an image that can carry a label, and has a progress bar in a button and an image in a button. |
| [ButtonGhost](../rhodist-pilot-spark-android/spark-buttonghost.md) | spark | Jetpack Compose | 92.8 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and an image. Only ButtonGhost has an image that can carry a label, and has a progress bar in a button and an image in a button. |
| [ButtonIntentScenario](../rhodist-pilot-spark-android/spark-catalog-buttonintentscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and an image. Only ButtonIntentScenario has an image that can carry a label, and has a progress bar in a button and an image in a button. |
| [ButtonLoadingScenario](../rhodist-pilot-spark-android/spark-catalog-buttonloadingscenario.md) | spark-catalog | Jetpack Compose | 60.6 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and an image. Only ButtonLoadingScenario has an image that can carry a label, and has a progress bar in a button and an image in a button. |
| [ButtonOutlined](../rhodist-pilot-spark-android/spark-buttonoutlined.md) | spark | Jetpack Compose | 83.8 | Both are buttons. Both can appear only sometimes, have an image that can show an image or media, and have a button that can be disabled and be pressed. | Only this one can appear elsewhere on the page, and has text and an image. Only ButtonOutlined has an image that can carry a label, and has a progress bar in a button and an image in a button. |
