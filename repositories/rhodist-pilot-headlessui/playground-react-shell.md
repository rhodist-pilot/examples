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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
    ProductCard: [0.30, 0.72]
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
| [ProductCard](../rhodist-pilot-acme-storefront/acme-storefront-productcard.md) | @acme/storefront | Vue | 65.6 | Both have a heading that can show content, have an image that can show an image or media, and have a button that can show content and be pressed. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only ProductCard has a button that can be disabled, has text that can show content, and has a button in an article. Not found in this one: what it is for. |
| [YearPickerMenuButton](../compose-material3/material3-yearpickermenubutton.md) | material3 | Jetpack Compose | 68.1 | Both have an image that can show an image or media and carry a label, and have a button that can show content and be pressed. | Only this one has a button that can open a popup and carry a label, and has a heading that can show content. Only YearPickerMenuButton has room for content in a button and a button. Not found in this one: what it is for. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both have a button that can carry a label and be pressed, have an image that can show an image or media, and have an image in a button. | Only this one has a button that can open a popup and show content, and has a heading that can show content. Only TextFieldClearButton has a button. Not found in this one: what it is for. |
| [SparkButtonAi](../rhodist-pilot-spark-android/spark-sparkbuttonai.md) | spark | Jetpack Compose | 87.9 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonAi has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [SparkButtonBoost](../rhodist-pilot-spark-android/spark-sparkbuttonboost.md) | spark | Jetpack Compose | 86.4 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonBoost has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [SparkButtonContrast](../rhodist-pilot-spark-android/spark-sparkbuttoncontrast.md) | spark | Jetpack Compose | 90.9 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonContrast has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
| [SparkButtonDanger](../rhodist-pilot-spark-android/spark-sparkbuttondanger.md) | spark | Jetpack Compose | 83.3 | Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has a button that can open a popup and carry a label, and has an image in a navigation. Only SparkButtonDanger has a button that can be disabled, and has a progress bar in a button and room for content in a button. Not found in this one: what it is for. |
