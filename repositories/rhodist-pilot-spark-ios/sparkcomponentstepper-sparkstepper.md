---
name: SparkStepper
repository: rhodist-pilot/spark-ios
source: Modules/Components/Stepper/Sources/Core/View/SparkStepper.swift
framework: SwiftUI
written or installed: written
owner: none
score: 69.48
findings:
  - accessibility tests
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - input defaults
  - input documentation
  - input naming
  - interaction tests
  - keyboard operability
  - loading state handling
  - null tolerance
  - style overrides
  - text overflow handling
  - translatable text
  - usage examples
very similar components:
  - IconButtonView
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkStepper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkStepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkStepper"]{0.5000, 1.0000, 0.6905, 0.5816, 0.4154, 1.0000, 1.0000, 1.0000, 0.2500, 0.4800, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: decrementImage, format, incrementImage, step, theme. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: decrementImage (slot), incrementImage (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["IconButtonView"] --> c["SparkStepper"]
```

## Similarity

```mermaid
quadrantChart
    title SparkStepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonView: [0.75, 0.48]
    ButtonView: [0.71, 0.44]
    ButtonContainerView: [0.67, 0.68]
    ChipOutlined: [0.67, 0.76]
    ChipTinted: [0.67, 0.76]
    AppButton: [0.59, 0.43]
    ChipDashed: [0.57, 0.83]
    FilledIconButton: [0.57, 0.79]
```

The most similar is IconButtonView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [IconButtonView](sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can be hidden. |
| [ButtonView](sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can be hidden. Only ButtonView has text. |
| [ButtonContainerView](sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can be hidden and appear only sometimes, and has room for content. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can be hidden and appear only sometimes, and has room for content. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can be hidden and appear only sometimes, and has room for content. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can be hidden, and has room for content. Only AppButton has a button that can show content, and has text in a button and room for content in a button. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can be hidden and appear only sometimes, and has room for content. Only ChipDashed has a button that can show content, and has room for content in a button. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can be hidden and appear only sometimes, and has room for content. Only FilledIconButton has a button that can show content, and has room for content in a button. |
