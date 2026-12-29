---
name: App
repository: rhodist-pilot/headlessui
source: playgrounds/react/page-examples/transitions/full-page-examples/layout-with-sidebar.tsx
framework: React
written or installed: written
owner: none
score: 51.37
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - form integration
  - keyboard operability
  - no known vulnerabilities
  - semantic elements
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
rhodist version: source-104857db1256
---

# App

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title App
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["App"]{0.9444, 1.0000, 0.5000, 0.0000, 0.0000, 0.0000, 1.0000, 0.3708, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 15 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. Update or replace them, critical ones first. _Effort: medium._
- **Dependency tree size.** Installing the component brings in 123 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `layout-with-sidebar.tsx:111`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  p0["Transition"] --> c["App"]
  p1["Transition.Child"] --> c
```

## Similarity

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    App: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingInput: [0.32, 0.89]
    SparkUserAvatar: [0.31, 0.80]
    Avatar: [0.30, 0.94]
    SparkCompanyAvatar: [0.30, 0.80]
    TextFieldClearButton: [0.29, 0.72]
    DismissIcon: [0.27, 0.89]
    UpNavigationIcon: [0.26, 0.97]
    SparkSelectTrailingIcon: [0.26, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingInput](../rhodist-pilot-known-components/acmeratingkit-ratinginput.md) | AcmeRatingKit | UIKit | 74.9 | Both have a button that can carry a label and be pressed, and have an image that can show an image or media and carry a label. | Only this one can take focus, has a search field that can show a hint, and has a search field in a form. Only RatingInput can appear only sometimes. Not found in RatingInput: what it is for. |
| [SparkUserAvatar](../rhodist-pilot-spark-ios/sparkcomponentavatar-sparkuseravatar.md) | SparkComponentAvatar | SwiftUI | 69.5 | Both can show a hint, have an image that can show an image or media, and have a button that can be pressed. | This one is a search field and SparkUserAvatar is a button. Only this one can take focus, has a button that can carry a label, and has an image that can carry a label. Only SparkUserAvatar can appear only sometimes. |
| [Avatar](../rhodist-pilot-spark-ios/sparkcomponentavatar-avatar.md) | SparkComponentAvatar | SwiftUI | 77.7 | Both can show a hint, have an image that can show an image or media, and have a button that can be pressed. | This one is a search field and Avatar is a button. Only this one can take focus, has a button that can carry a label, and has an image that can carry a label. Only Avatar can appear only sometimes. |
| [SparkCompanyAvatar](../rhodist-pilot-spark-ios/sparkcomponentavatar-sparkcompanyavatar.md) | SparkComponentAvatar | SwiftUI | 69.3 | Both can show a hint, have an image that can show an image or media, and have a button that can be pressed. | This one is a search field and SparkCompanyAvatar is a button. Only this one can take focus, has a button that can carry a label, and has an image that can carry a label. Only SparkCompanyAvatar can appear only sometimes. |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both have a button that can carry a label and be pressed, and have an image that can show an image or media. | This one is a search field and TextFieldClearButton is a button. Only this one can take focus, has a search field that can show a hint, and has an image that can carry a label. Only TextFieldClearButton has an image in a button. |
| [DismissIcon](../rhodist-pilot-spark-android/spark-dismissicon.md) | spark | Jetpack Compose | 74.7 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | Only this one can take focus, has a search field that can show a hint, and has a button that can carry a label. Only DismissIcon has text in a tooltip and an image in a button. Not found in DismissIcon: what it is for. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | This one is a search field and UpNavigationIcon is a button. Only this one can take focus, has a search field that can show a hint, and has a button that can carry a label. Only UpNavigationIcon has an image in a button. |
| [SparkSelectTrailingIcon](../rhodist-pilot-spark-android/spark-sparkselecttrailingicon.md) | spark | Jetpack Compose | 79.8 | Both have an image that can show an image or media and carry a label, and have a button that can be pressed. | This one is a search field and SparkSelectTrailingIcon is an image. Only this one can take focus, has a search field that can show a hint, and has a button that can carry a label. Only SparkSelectTrailingIcon can appear only sometimes, and has an image in a button. |
