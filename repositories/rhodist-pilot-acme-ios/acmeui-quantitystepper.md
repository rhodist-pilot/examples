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
rhodist version: source-42e1f44fabbe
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

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (4 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._
- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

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
