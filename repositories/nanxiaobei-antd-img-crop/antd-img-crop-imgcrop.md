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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: quality, fillColor, zoomSlider, rotationSlider, aspectSlider, showReset, resetText, aspect, minZoom, maxZoom, minAspect, maxAspect, cropShape, showGrid, cropperProps, modalClassName, modalTitle, modalWidth, modalOk, modalCancel, onModalOk, onModalCancel, modalProps, beforeCrop, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 38 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 6 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `antd-img-crop.esm.js:181`: Catch parameter 'err' is caught but never used.
  - `antd-img-crop.esm.js:203`: Expected expression to be used
  - `antd-img-crop.esm.js:212`: This generator function does not have `yield`
  - `antd-img-crop.esm.js:218`: This generator function does not have `yield`
  - `antd-img-crop.esm.js:227`: Expected expression to be used
  - `antd-img-crop.esm.js:232`: Expected expression to be used

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 75.3 KB of code from outside its repository, mostly from react-easy-crop, tslib, normalize-wheel. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showReset / showGrid. Combine them into a single input that lists the options. _Effort: large._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
