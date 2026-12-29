---
name: ButtonUIView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift
framework: UIKit
written or installed: written
owner: none
score: 77.2
findings:
  - accessibility tests
  - boolean input hygiene
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ButtonUIView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ButtonUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ButtonUIView"]{1.0000, 0.6667, 0.5143, 0.5400, 1.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: accessibilityLabel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **On/off inputs.** Some on/off inputs look like one choice split into several: isEnabled / isSelected / isHighlighted. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ButtonMainUIView"] --> c["ButtonUIView"]
  c --> u0["SnackbarUIView"]
```

**Components built on ButtonUIView**

- [SnackbarUIView](spark-snackbaruiview.md)

## Similarity

```mermaid
quadrantChart
    title ButtonUIView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ButtonUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderHandleUIControlDeprecated: [0.74, 0.47]
    FocusSentinel: [0.72, 0.45]
    TabGroup: [0.72, 0.53]
    SparkChip: [0.68, 0.57]
    CheckboxUIView: [0.57, 0.50]
    ClearButton: [0.57, 0.51]
    ButtonMainUIView: [0.57, 0.58]
    NzTextCopy: [0.57, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one has text. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only FocusSentinel can appear only sometimes and show content. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only TabGroup can appear only sometimes and show content. Not found in TabGroup: what it is made of. |
| [SparkChip](sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both are buttons. Both can be hidden, and have a button that can be pressed. | Only this one has text. Only SparkChip can appear only sometimes. |
| [CheckboxUIView](spark-checkboxuiview.md) | Spark | UIKit | 77.0 | Both are buttons. Both have a button that can be pressed, and have text. | Only this one can be hidden, and has text. Only CheckboxUIView has text in a button. |
| [ClearButton](sparkcomponentformfield-clearbutton.md) | SparkComponentFormField | SwiftUI | 77.7 | Both are buttons. Both have a button that can be pressed, and have text. | Only this one can be hidden, and has text. Only ClearButton has text in a button. |
| [ButtonMainUIView](spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | Only this one can be hidden, and has text. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | Only this one can be hidden, and has text. |
