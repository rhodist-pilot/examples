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
rhodist version: source-42e1f44fabbe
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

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
