---
name: Shell
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/transitions/full-page-examples/full-page-transition.tsx
framework: React
written or installed: written
owner: none
score: 52.44
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - no known vulnerabilities
  - pluralization
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Shell

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Shell
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Shell"]{1.0000, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.6000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FullPageTransition"] --> c["Shell"]
  p1["Transition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Shell
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Shell: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingInput: [0.31, 0.87]
    ProductCard: [0.30, 0.74]
    YearPickerMenuButton: [0.30, 0.76]
    TextFieldClearButton: [0.27, 0.70]
    SparkButtonAi: [0.27, 0.97]
    SparkButtonBoost: [0.27, 0.97]
    SparkButtonContrast: [0.27, 0.97]
    SparkButtonDanger: [0.27, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingInput](../rhodist-pilot-known-components/acmeratingkit-ratinginput.md) | AcmeRatingKit | UIKit | 74.9 | Both have a button that can carry a label and be pressed, and have an image that can show an image or media and carry a label. | Only this one has a button that can open a popup and show content, and has a heading that can show content. Only RatingInput has a button, text and an image. Not found in either: what it is for. |
| [ProductCard](../rhodist-pilot-acme-storefront/acme-storefront-productcard.md) | @acme/storefront | Vue | 67.0 | Both have a heading that can show content, have an image that can show an image or media, and have a button that can show content and be pressed. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only ProductCard has a button that can be disabled, has text that can show content, and has a button in an article. Not found in this one: what it is for. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both have an image that can show an image or media and carry a label, and have a button that can show content and be pressed. | Only this one has a button that can open a popup and carry a label, and has a heading that can show content. Only YearPickerMenuButton has room for content in a button and a button. Not found in this one: what it is for. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both have a button that can carry a label and be pressed, have an image that can show an image or media, and have an image in a button. | Only this one has a button that can open a popup and show content, and has a heading that can show content. Only TextFieldClearButton has a button. Not found in this one: what it is for. |
| [SparkButtonAi](../rhodist-pilot-spark-android/spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonAi has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [SparkButtonBoost](../rhodist-pilot-spark-android/spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonBoost has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [SparkButtonContrast](../rhodist-pilot-spark-android/spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonContrast has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [SparkButtonDanger](../rhodist-pilot-spark-android/spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonDanger has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
