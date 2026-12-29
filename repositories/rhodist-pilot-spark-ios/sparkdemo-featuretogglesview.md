---
name: FeatureTogglesView
repository: rhodist-pilot/spark-ios
source: Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 67.59
findings:
  - button name
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few hardcoded values
  - image name
  - interaction tests
  - pluralization
  - style overrides
  - text overflow handling
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FeatureTogglesView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FeatureTogglesView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["FeatureTogglesView"]{0.5294, 0.7711, 1.0000, 0.4000, 0.7077, 1.0000, 1.0000, 1.0000, 0.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._
- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title FeatureTogglesView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FeatureTogglesView: [0.93, 0.50] radius: 8, color: #1a7f37
    QuantityStepper: [0.54, 0.44]
    FloatingActionButton: [0.53, 0.77]
    LargeFloatingActionButton: [0.53, 0.77]
    SmallFloatingActionButton: [0.53, 0.77]
    SparkRatingInput: [0.47, 0.66]
    SparkUITextLink: [0.46, 0.82]
    SparkSelectTrailingIcon: [0.45, 0.70]
    SnackbarUIView: [0.42, 0.74]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [QuantityStepper](../rhodist-pilot-acme-ios/acmeui-quantitystepper.md) | AcmeUI | SwiftUI | 64.0 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | Only this one has a button in a list and a region in a list. Only QuantityStepper has a button and text. Not found in QuantityStepper: what it is for. |
| [FloatingActionButton](../rhodist-pilot-spark-android/spark-floatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | This one is a list and FloatingActionButton is a button. Only this one has a button in a list and a region in a list. |
| [LargeFloatingActionButton](../rhodist-pilot-spark-android/spark-largefloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | This one is a list and LargeFloatingActionButton is a button. Only this one has a button in a list and a region in a list. |
| [SmallFloatingActionButton](../rhodist-pilot-spark-android/spark-smallfloatingactionbutton.md) | spark | Jetpack Compose | 83.7 | Both have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | This one is a list and SmallFloatingActionButton is a button. Only this one has a button in a list and a region in a list. |
| [SparkRatingInput](sparkcomponentrating-sparkratinginput.md) | SparkComponentRating | SwiftUI | 77.5 | Both are lists. Both can appear only sometimes, have an image that can show an image or media, and have a list. | Only this one has a button that can be pressed, and has a button in a list. Only SparkRatingInput can appear elsewhere on the page, and has an image in a list. |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both have an image that can show an image or media, have a button that can be pressed, and have text in a button. | This one is a list and SparkUITextLink is a button. Only this one has a button in a list and a region in a list. Only SparkUITextLink can be hidden. |
| [SparkSelectTrailingIcon](../rhodist-pilot-spark-android/spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both can appear only sometimes, have an image that can show an image or media, have a button that can be pressed, and have an image in a button. | This one is a list and SparkSelectTrailingIcon is an image. Only this one has a button in a list and a region in a list. Only SparkSelectTrailingIcon has an image that can carry a label, and has a button. |
| [SnackbarUIView](spark-snackbaruiview.md) | Spark | UIKit | 82.3 | Both have an image that can show an image or media, have a button that can be pressed, and have text. | Only this one has a region in a list and a list in a region. Only SnackbarUIView can be hidden. Not found in SnackbarUIView: what it is for. |
