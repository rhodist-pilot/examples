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
rhodist version: source-42e1f44fabbe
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 15 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.2 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.2 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.2 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 40 more. _Effort: medium._
- **Dependency tree size.** The resolved dependency tree contains 123 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
