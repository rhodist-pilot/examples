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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: decrementImage, format, incrementImage, step, theme. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: decrementImage (slot), incrementImage (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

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
