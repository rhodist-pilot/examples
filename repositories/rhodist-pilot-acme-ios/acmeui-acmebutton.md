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
rhodist version: source-28849daf2d67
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

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 2 found. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: action (event). _Effort: large._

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
