---
name: AcmeButton
repository: rhodist-pilot/acme-ios
source: Sources/AcmeUI/AcmeButton.swift
framework: SwiftUI
written or installed: written
owner: none
score: 83.89
findings:
  - accessibility tests
  - changelog
  - composed content
  - edge case coverage
  - input naming
  - interaction tests
  - style overrides
  - text overflow handling
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-104857db1256
---

# AcmeButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AcmeButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AcmeButton"]{1.0000, 1.0000, 0.8571, 0.8125, 0.3077, 1.0000, 1.0000, 1.0000, 0.7778, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 2 usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: action (event). Rename them to match. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title AcmeButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AcmeButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · AcmeButton: [0.68, 0.63]
    Button · AcmeButtonUIKit: [0.67, 0.62]
    Button · acme-button: [0.58, 0.67]
    CheckboxView: [0.51, 0.44]
    SparkUIRadioButton: [0.49, 0.43]
    Button · acme/react: [0.48, 0.66]
    Dropdown.Trigger: [0.47, 0.44]
    SparkStepper: [0.46, 0.26]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Button · AcmeButton](../rhodist-pilot-known-components/acmebutton-button.md) | AcmeButton | SwiftUI | 92.0 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, be disabled and be pressed. | Only this one has text that can show content, and has text in a button. Only Button · AcmeButton has a button that can carry a label, and has room for content in a button. |
| [Button · AcmeButtonUIKit](../rhodist-pilot-known-components/acmebuttonuikit-button.md) | AcmeButtonUIKit | UIKit | 91.1 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, be disabled and be pressed. | Only this one can appear only sometimes. Only Button · AcmeButtonUIKit has an image that can be hidden and show an image or media, and has a button that can carry a label. |
| [Button · acme-button](../rhodist-pilot-known-components/acme-button-button.md) | acme-button | Jetpack Compose | 94.1 | Both are buttons. Both have a progress bar that can be hidden, and have a button that can describe its value in words, be disabled and be pressed. | Only this one has text that can show content, and has text in a button. Only Button · acme-button has a button that can carry a label, and has an image that can show an image or media and carry a label. |
| [CheckboxView](../rhodist-pilot-spark-ios/sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both are buttons. Both can appear only sometimes, have a button that can describe its value in words and be pressed, and have text in a button. | Only this one has a progress bar that can be hidden, has a button that can be disabled, and has text that can show content. Only CheckboxView can be selected and appear elsewhere on the page. |
| [SparkUIRadioButton](../rhodist-pilot-spark-ios/spark-sparkuiradiobutton.md) | Spark | UIKit | 80.0 | Both are buttons. Both can describe its value in words and be hidden, have a button that can be pressed, and have text in a button. | Only this one has a progress bar that can be hidden, has a button that can be disabled, and has text that can show content. Only SparkUIRadioButton has text that can be hidden. |
| [Button · @acme/react](../rhodist-pilot-acme-design-system/acme-react-button.md) | @acme/react | React | 93.3 | Both are buttons. Both can be hidden, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words. Only Button · @acme/react has a button that can show that it is busy, has text that can be hidden, and has room for content in text. |
| [Dropdown.Trigger](../rhodist-pilot-spark-web/spark-ui-components-dropdown-trigger.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both can appear only sometimes, have a button that can be disabled and be pressed, and have text that can show content. | Only this one has a progress bar that can be hidden, and has a button that can describe its value in words. Only Dropdown.Trigger has an icon in a button, room for content in text and text. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both are buttons. Both can be hidden and appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a progress bar that can be hidden, has a button that can describe its value in words, and has text that can show content. Only SparkStepper has room for content. |
