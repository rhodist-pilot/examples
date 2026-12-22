---
name: ImgCrop
repository: nanxiaobei/antd-img-crop
source: dist/antd-img-crop.esm.js
framework: React
written or installed: installed
author: nanxiaobei@gmail.com
score: 70.06
findings:
  - boolean input hygiene
  - component description
  - few inputs
  - import hygiene
  - input defaults
  - input documentation
  - locale aware formatting
  - null tolerance
  - simple functions
  - ssr compatibility
  - style overrides
  - translatable text
  - tree shakability
very similar components: none
component version: 4.30.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# ImgCrop

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ImgCrop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ImgCrop"]{1.0000, 1.0000, 0.7630, 0.0000, 0.6667, 0.6667, 1.0000, 0.1667, 0.6667, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: quality, fillColor, zoomSlider, rotationSlider, aspectSlider, showReset, resetText, aspect, minZoom, maxZoom, minAspect, maxAspect, cropShape, showGrid, cropperProps, modalClassName, modalTitle, modalWidth, modalOk, modalCancel, onModalOk, onModalCancel, modalProps, beforeCrop, children. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 38. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 6 errors. This does not affect the score. _Effort: medium._
  - `antd-img-crop.esm.js:181`: Catch parameter 'err' is caught but never used.
  - `antd-img-crop.esm.js:203`: Expected expression to be used
  - `antd-img-crop.esm.js:212`: This generator function does not have `yield`
  - `antd-img-crop.esm.js:218`: This generator function does not have `yield`
  - `antd-img-crop.esm.js:227`: Expected expression to be used
  - `antd-img-crop.esm.js:232`: Expected expression to be used

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 75.3 KB of code from outside its repository, most of it from react-easy-crop, tslib, normalize-wheel. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showReset / showGrid. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["AntButton"] --> c["ImgCrop"]
  p1["AntModal"] --> c
  p2["AntSlider"] --> c
  p3["Cropper"] --> c
  p4["EasyCrop$1"] --> c
  p5["Fragment"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ImgCrop
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ImgCrop: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonView: [0.52, 0.43]
    IconButtonView: [0.52, 0.47]
    AppButton: [0.51, 0.42]
    Dropdown.Trigger: [0.48, 0.67]
    ChipDashed: [0.46, 0.82]
    FilledIconButton: [0.46, 0.78]
    IconButton: [0.46, 0.78]
    ButtonContainerView: [0.46, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can show content, and has a button in a region and a region. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one can show content, and has a button in a region and a region. Not found in this one: what it is for. |
| [AppButton](../rhodist-pilot-acme-storefront/acme-storefront-appbutton.md) | @acme/storefront | Vue | 65.4 | Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a button in a region, a region and room for content. Only AppButton has text in a button and room for content in a button. Not found in this one: what it is for. |
| [Dropdown.Trigger](../rhodist-pilot-spark-web/spark-ui-components-dropdown-trigger.md) | @spark-ui/components | React | 80.5 | Both can appear only sometimes, and have a button that can be disabled and be pressed. | Only this one has a button in a region, a region and room for content. Only Dropdown.Trigger has an icon in a button, text in a button and room for content in text. Not found in this one: what it is for. |
| [ChipDashed](../rhodist-pilot-spark-android/spark-chipdashed.md) | spark | Jetpack Compose | 89.4 | Both can show content, and have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has a button in a region and a region. Only ChipDashed has room for content in a button. Not found in this one: what it is for. |
| [FilledIconButton](../rhodist-pilot-spark-android/spark-fillediconbutton.md) | spark | Jetpack Compose | 86.9 | Both can show content, and have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has a button in a region and a region. Only FilledIconButton has room for content in a button. Not found in this one: what it is for. |
| [IconButton](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) | spark | Jetpack Compose | 86.9 | Both can show content, and have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has a button in a region and a region. Only IconButton has room for content in a button. Not found in this one: what it is for. |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both have a button that can be disabled and be pressed. | Only this one can appear only sometimes, and has a button in a region and a region. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
