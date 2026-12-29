---
name: SparkSegmentedControl
repository: rhodist-pilot/spark-ios
source: Modules/Components/SegmentedControl/Sources/Core/View/Public/SparkSegmentedControl.swift
framework: SwiftUI
written or installed: written
owner: none
score: 83.35
findings:
  - button name
  - controlled uncontrolled support
  - edge case coverage
  - empty state handling
  - error containment
  - input naming
  - interaction tests
  - pluralization
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SparkSegmentedControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkSegmentedControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkSegmentedControl"]{0.6923, 1.0000, 0.7857, 0.7857, 0.6462, 1.0000, 1.0000, 1.0000, 0.7500, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Button names.** Some buttons have no name for screen readers to announce. Give every button visible text or a label, including icon-only buttons. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title SparkSegmentedControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkSegmentedControl: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchView: [0.36, 0.24]
    CheckboxView: [0.33, 0.45]
    AcmeButton: [0.33, 0.51]
    FeatureTogglesView: [0.32, 0.24]
    Button: [0.31, 0.64]
    ProgressTrackerVerticalView: [0.30, 0.31]
    FileUploadComponentView: [0.28, 0.53]
    ListBody: [0.28, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchView](sparkcomponentswitch-switchview.md) | SparkComponentSwitch | SwiftUI | 67.6 | Both are lists. Both can describe its value in words, be disabled, be pressed and appear only sometimes. | Only this one can open a popup and appear elsewhere on the page. Only SwitchView can be hidden, has text that can set how many lines it shows, and has text in a list. |
| [CheckboxView](sparkcomponentcheckbox-checkboxview.md) | SparkComponentCheckbox | SwiftUI | 80.5 | Both can appear elsewhere on the page and appear only sometimes, and have a button that can describe its value in words and be pressed. | This one is a list and CheckboxView is a button. Only this one can open a popup, has a button that can be disabled, and has a button in a list. Only CheckboxView can be selected, and has text in a button. |
| [AcmeButton](../rhodist-pilot-acme-ios/acmeui-acmebutton.md) | AcmeUI | SwiftUI | 83.9 | Both can appear only sometimes, and have a button that can describe its value in words, be disabled and be pressed. | This one is a list and AcmeButton is a button. Only this one can open a popup and appear elsewhere on the page, and has a button in a list. Only AcmeButton has a progress bar that can be hidden, has text that can show content, and has text in a button. |
| [FeatureTogglesView](sparkdemo-featuretogglesview.md) | SparkDemo | SwiftUI | 67.6 | Both are lists. Both can appear only sometimes, have a button that can be pressed, and have a button in a list. | Only this one can open a popup, and has a button that can describe its value in words and be disabled. Only FeatureTogglesView has an image that can show an image or media, and has a region in a list and an image in a button. |
| [Button](../rhodist-pilot-known-components/acmebutton-button.md) | AcmeButton | SwiftUI | 92.0 | Both can appear only sometimes, and have a button that can describe its value in words, be disabled and be pressed. | This one is a list and Button is a button. Only this one can open a popup and appear elsewhere on the page, and has a button in a list. Only Button has a progress bar that can be hidden, has a button that can carry a label, and has room for content in a button. |
| [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both can be disabled and appear only sometimes, and have a list. | Only this one can open a popup and appear elsewhere on the page, and has a button that can describe its value in words. |
| [FileUploadComponentView](sparkdemo-fileuploadcomponentview.md) | SparkDemo | SwiftUI | 85.4 | Both can open a popup, appear elsewhere on the page and appear only sometimes, and have a button that can be pressed. | Only this one has a button that can describe its value in words and be disabled. Only FileUploadComponentView can be hidden. Not found in FileUploadComponentView: what it is for. |
| [ListBody](../rhodist-pilot-ant-design/antd-listbody.md) | antd | React | 75.5 | Both are lists. Both can appear only sometimes, have a button that can be disabled and be pressed, and have a list. | Only this one can open a popup and appear elsewhere on the page, and has a button that can describe its value in words. Only ListBody has a list that can scroll, has a list item that can carry a label, and has text that can react to hover. |
