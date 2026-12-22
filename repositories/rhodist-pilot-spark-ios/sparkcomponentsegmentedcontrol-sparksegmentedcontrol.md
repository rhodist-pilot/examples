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
rhodist version: source-28849daf2d67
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Button names.** Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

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
