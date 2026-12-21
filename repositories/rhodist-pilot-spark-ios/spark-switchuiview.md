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
rhodist version: source-42e1f44fabbe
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

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (4 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 41. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 657 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isOn / isEnabled. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
