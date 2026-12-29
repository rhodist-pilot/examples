---
name: QuantityStepper
repository: rhodist-pilot/acme-ios
source: Sources/AcmeUI/QuantityStepper.swift
framework: SwiftUI
written or installed: written
owner: none
score: 63.98
findings:
  - accessibility tests
  - border tokens
  - button name
  - changelog
  - color tokens
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few hardcoded values
  - image name
  - interaction tests
  - spacing tokens
  - style overrides
  - text overflow handling
  - theme compatibility
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: unknown
contract version: 0.1.0
rhodist version: source-104857db1256
---

# QuantityStepper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QuantityStepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["QuantityStepper"]{0.5294, 0.2925, 0.9167, 0.5625, 0.3077, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 4 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title QuantityStepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QuantityStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatingActionButton: [0.65, 0.83]
    LargeFloatingActionButton: [0.65, 0.83]
    SmallFloatingActionButton: [0.65, 0.83]
    FeatureTogglesView: [0.54, 0.56]
    SparkUITextLink: [0.52, 0.88]
    UpNavigationIcon: [0.51, 0.77]
    SnackbarUIView: [0.48, 0.80]
    SparkSelectTrailingIcon: [0.48, 0.76]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has text. Not found in this one: what it is for. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has text. Not found in this one: what it is for. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has text. Not found in this one: what it is for. |
| [FeatureTogglesView](../rhodist-pilot-spark-ios/sparkdemo-featuretogglesview.md) | SparkDemo | SwiftUI | 67.6 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button and text. Only FeatureTogglesView has a button in a list and a region in a list. Not found in this one: what it is for. |
| [SparkUITextLink](../rhodist-pilot-spark-ios/spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both have an image that can show an image or media, have a button that can be pressed, and have text. | Only this one has an image in a button and text. Only SparkUITextLink can be hidden, and has text in a button. Not found in this one: what it is for. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has text. Only UpNavigationIcon has an image that can carry a label. Not found in this one: what it is for. |
| [SnackbarUIView](../rhodist-pilot-spark-ios/spark-snackbaruiview.md) | Spark | UIKit | 82.3 | Both have an image that can show an image or media, have a button that can be pressed, and have text. | Only this one has an image in a button. Only SnackbarUIView can be hidden. Not found in either: what it is for. |
| [SparkSelectTrailingIcon](../rhodist-pilot-spark-android/spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has text. Only SparkSelectTrailingIcon can appear only sometimes, and has an image that can carry a label. Not found in this one: what it is for. |
