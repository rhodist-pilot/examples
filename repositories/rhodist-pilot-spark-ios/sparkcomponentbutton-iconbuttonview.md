---
name: IconButtonView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Public/Icon/IconButtonView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 68.48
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
  - usage examples
very similar components:
  - ButtonContainerView
  - ButtonView
  - ChipOutlined
  - ChipTinted
  - SparkStepper
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# IconButtonView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconButtonView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["IconButtonView"]{0.5000, 1.0000, 0.6667, 0.5714, 0.4154, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: action (event). Rename them to match. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["ButtonContainerView"] --> c["IconButtonView"]
  p1["ButtonImageView"] --> c
  c --> u0["SparkStepper"]
```

**Components built on IconButtonView**

- [SparkStepper](sparkcomponentstepper-sparkstepper.md)

## Similarity

```mermaid
quadrantChart
    title IconButtonView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconButtonView: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonView: [0.79, 0.45]
    SparkStepper: [0.75, 0.53]
    ButtonContainerView: [0.75, 0.70]
    ChipOutlined: [0.75, 0.77]
    ChipTinted: [0.75, 0.77]
    AppButton: [0.64, 0.45]
    ChipDashed: [0.62, 0.85]
    FilledIconButton: [0.62, 0.81]
```

The most similar is ButtonView. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonView](sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only ButtonView has text. |
| [SparkStepper](sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 70.5 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only SparkStepper can be hidden. |
| [ButtonContainerView](sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has room for content. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has room for content. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has room for content. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both are buttons. Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has room for content. Only AppButton has a button that can show content, and has text in a button and room for content in a button. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has room for content. Only ChipDashed has a button that can show content, and has room for content in a button. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both are buttons. Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has room for content. Only FilledIconButton has a button that can show content, and has room for content in a button. |
