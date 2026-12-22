---
name: SparkUIButton
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/UIKit/SparkUIButton.swift
framework: UIKit
written or installed: written
owner: none
score: 86.5
findings:
  - accessibility tests
  - boolean input hygiene
  - edge case coverage
  - few inputs
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - small files
  - usage examples
very similar components:
  - SparkUITextLink
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SparkUIButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIButton"]{1.0000, 1.0000, 0.7765, 0.7689, 0.4154, 1.0000, 0.9500, 1.0000, 1.0000, 0.6923, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: accessibilityLabel. _Effort: small._

#### API Design

- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isLoading / isEnabled / isSelected / isHighlighted. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **File size.** The component is 480 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ButtonUIImageView"] --> c["SparkUIButton"]
  p1["ButtonUISpinner"] --> c
  c --> u0["MicroAnimationContentUIView"]
```

**Components built on SparkUIButton**

- [MicroAnimationContentUIView](spark-microanimationcontentuiview.md)

## Similarity

```mermaid
quadrantChart
    title SparkUIButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITextLink: [0.75, 0.51]
    MicroAnimationContentUIView: [0.71, 0.36]
    SparkUICheckbox: [0.71, 0.38]
    ProgressTrackerIndicatorUIControl: [0.69, 0.39]
    SparkUISwitch: [0.68, 0.33]
    SparkUIChip: [0.65, 0.47]
    TextLinkUIView: [0.64, 0.36]
    ChipUIView: [0.62, 0.33]
```

The most similar is SparkUITextLink. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUITextLink](spark-sparkuitextlink.md) | Spark | UIKit | 86.9 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has text that can be hidden. |
| [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) | Spark | UIKit | 78.0 | Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Not found in MicroAnimationContentUIView: what it is for. |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only SparkUICheckbox can describe its value in words. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only ProgressTrackerIndicatorUIControl has an image that can be hidden, and has text that can show content. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only SparkUISwitch can describe its value in words. |
| [SparkUIChip](spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only SparkUIChip has an image that can be hidden, and has a button that can carry a label. |
| [TextLinkUIView](spark-textlinkuiview.md) | Spark | UIKit | 78.1 | Both are buttons. Both can be hidden, have an image that can show an image or media, have a button that can be pressed, and have text in a button. | Only this one has text that can be hidden. Only TextLinkUIView has a button that can show an image or media. |
| [ChipUIView](spark-chipuiview.md) | Spark | UIKit | 76.3 | Both are buttons. Both have an image that can show an image or media, have text that can be hidden, have a button that can be pressed, and have text in a button. | Only ChipUIView has an image that can be hidden, has a button that can show content, and has a menu item in a button. |
