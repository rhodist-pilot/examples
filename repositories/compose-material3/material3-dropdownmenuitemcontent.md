---
name: DropdownMenuItemContent
repository: compose/material3
source: commonMain/androidx/compose/material3/Menu.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 77.04
findings:
  - component description
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - semantic elements
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownMenuItemContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenuItemContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DropdownMenuItemContent"]{0.7500, 1.0000, 0.8500, 0.0000, 0.4286, 0.9383, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text, onClick, modifier, leadingIcon, trailingIcon, enabled, colors, contentPadding, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: text (slot), leadingIcon (slot), trailingIcon (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 342 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["DropdownMenuItemContent"]
  p1["ProvideTextStyle"] --> c
  c --> u0["DropdownMenuItem"]
```

**Components built on DropdownMenuItemContent**

- [DropdownMenuItem](material3-dropdownmenuitem.md)

## Similarity

```mermaid
quadrantChart
    title DropdownMenuItemContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenuItemContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonView: [0.34, 0.31]
    IconButtonView: [0.34, 0.36]
    ImgCrop: [0.30, 0.38]
    ButtonContainerView: [0.27, 0.55]
    ChipOutlined: [0.27, 0.63]
    ChipTinted: [0.27, 0.63]
    SparkStepper: [0.27, 0.39]
    Chip: [0.27, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttonview.md) | SparkComponentButton | SwiftUI | 65.7 | Both can be disabled, be pressed and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [IconButtonView](../rhodist-pilot-spark-ios/sparkcomponentbutton-iconbuttonview.md) | SparkComponentButton | SwiftUI | 68.5 | Both can be disabled, be pressed and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) | antd-img-crop | React | 70.1 | Both can be disabled, be pressed, appear only sometimes and show content. | Only ImgCrop has a button in a region. Not found in either: what it is for. |
| [ButtonContainerView](../rhodist-pilot-spark-ios/sparkcomponentbutton-buttoncontainerview.md) | SparkComponentButton | SwiftUI | 80.2 | Both can be disabled and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. |
| [ChipOutlined](../rhodist-pilot-spark-android/spark-chipoutlined.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. |
| [ChipTinted](../rhodist-pilot-spark-android/spark-chiptinted.md) | spark | Jetpack Compose | 85.0 | Both can be disabled and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. |
| [SparkStepper](../rhodist-pilot-spark-ios/sparkcomponentstepper-sparkstepper.md) | SparkComponentStepper | SwiftUI | 70.5 | Both can be disabled, be pressed and appear only sometimes. | Only this one can show content. Only SparkStepper can be hidden. Not found in this one: what it is for. |
| [Chip](material3-chip.md) | material3 | Jetpack Compose | 68.5 | Both can be disabled, be pressed, appear only sometimes and show content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
