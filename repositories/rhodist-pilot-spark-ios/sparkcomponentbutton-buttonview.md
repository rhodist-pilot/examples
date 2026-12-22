---
name: ButtonView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Public/Button/ButtonView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 65.74
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - input defaults
  - input naming
  - interaction tests
  - keyboard operability
  - null tolerance
  - style overrides
  - text overflow handling
  - usage examples
very similar components:
  - IconButtonView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ButtonView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ButtonView"]{0.5000, 1.0000, 0.6667, 0.5714, 0.4154, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: action (event). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ButtonContainerView"] --> c["ButtonView"]
  p1["ButtonImageView"] --> c
  c --> u0["TextFieldSideView"]
```

**Components built on ButtonView**

- [TextFieldSideView](sparkdemo-textfieldsideview.md)

## Similarity

```mermaid
quadrantChart
    title ButtonView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonView: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonView: [0.79, 0.55]
    ButtonContainerView: [0.72, 0.74]
    ChipOutlined: [0.72, 0.82]
    ChipTinted: [0.72, 0.82]
    SparkStepper: [0.71, 0.56]
    AppButton: [0.65, 0.49]
    Dropdown.Trigger: [0.64, 0.75]
    ChipDashed: [0.60, 0.89]
```

The most similar is IconButtonView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButtonView](sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text. |
| [ButtonContainerView](sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has text and room for content. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has text and room for content. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has text and room for content. |
| [SparkStepper](sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 69.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text. Only SparkStepper can be hidden. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has text and room for content. Only AppButton has a button that can show content, and has text in a button and room for content in a button. |
| [Dropdown.Trigger](../rhodist-pilot-spark-web/spark-ui-components-dropdown-trigger.md) | @spark-ui/components | React | 80.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has room for content. Only Dropdown.Trigger has text that can show content, and has an icon in a button and text in a button. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has text and room for content. Only ChipDashed has a button that can show content, and has room for content in a button. |
