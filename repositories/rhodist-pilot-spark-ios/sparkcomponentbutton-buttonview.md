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
rhodist version: source-104857db1256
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

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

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
