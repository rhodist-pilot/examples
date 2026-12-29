---
name: SwitchUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Switch/Sources/Core/View/UIKit/SwitchUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 62.18
findings:
  - accessibility tests
  - boolean input hygiene
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - few todos
  - input defaults
  - interaction tests
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - theme compatibility
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SwitchUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SwitchUIView"]{0.3333, 0.4255, 0.6667, 0.5714, 0.3846, 1.0000, 0.6342, 1.0000, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 4 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Code Quality

- **Complexity.** One function has 41 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 657 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isOn / isEnabled. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SwitchUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUICheckbox: [0.37, 0.79]
    SparkUISwitch: [0.36, 0.74]
    ProgressTrackerIndicatorUIControl: [0.31, 0.79]
    MicroAnimationContentUIView: [0.30, 0.76]
    SparkUIButton: [0.30, 0.91]
    SparkUISnackbar: [0.30, 0.88]
    SparkUITag: [0.30, 0.90]
    FormFieldUIView: [0.30, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUICheckbox](spark-sparkuicheckbox.md) | Spark | UIKit | 79.6 | Both can describe its value in words and be pressed, have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop, and has text that can show content. Only SparkUICheckbox has text in a button. Not found in this one: what it is for. |
| [SparkUISwitch](spark-sparkuiswitch.md) | Spark | UIKit | 76.4 | Both can describe its value in words and be pressed, have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop, and has text that can show content. Only SparkUISwitch has text in a button. Not found in this one: what it is for. |
| [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) | Spark | UIKit | 79.7 | Both can be pressed, have an image that can show an image or media, and have text that can be hidden and show content. | Only this one can take drag and drop and describe its value in words, and has text. Only ProgressTrackerIndicatorUIControl has an image that can be hidden, and has text in a button. Not found in this one: what it is for. |
| [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) | Spark | UIKit | 78.0 | Both can be pressed, have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop and describe its value in words, and has text that can show content. Only MicroAnimationContentUIView has text in a button. Not found in either: what it is for. |
| [SparkUIButton](spark-sparkuibutton.md) | Spark | UIKit | 86.5 | Both can be pressed, have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop and describe its value in words, and has text that can show content. Only SparkUIButton has text in a button. Not found in this one: what it is for. |
| [SparkUISnackbar](spark-sparkuisnackbar.md) | Spark | UIKit | 84.9 | Both have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop and describe its value in words, and has text that can show content. Only SparkUISnackbar has an image that can be hidden. Not found in either: what it is for. |
| [SparkUITag](spark-sparkuitag.md) | Spark | UIKit | 86.2 | Both have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop and describe its value in words, and has text that can show content. Only SparkUITag has an image that can be hidden. Not found in either: what it is for. |
| [FormFieldUIView](spark-formfielduiview.md) | Spark | UIKit | 73.8 | Both can be pressed, have an image that can show an image or media, and have text that can be hidden. | Only this one can take drag and drop and describe its value in words, and has text that can show content. Only FormFieldUIView has a button that can show an image or media, and has an image that can be hidden. Not found in either: what it is for. |
