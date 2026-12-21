---
name: Input
repository: react-component/input
source: es/Input.js
framework: React
written or installed: installed
owner: none
score: 75.7
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - form integration
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 1.4.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Input"]{1.0000, 1.0000, 0.6193, 0.0211, 0.6667, 0.8750, 1.0000, 0.3704, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, prefixCls, type, onPressEnter, autoComplete, htmlSize, classNames, styles, count, onClear, prefix, suffix, addonBefore, addonAfter, classes, allowClear, onChange, onFocus, onBlur, onKeyDown, onKeyUp, disabled, className, maxLength, onCompositionStart, onCompositionEnd. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 17 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input count.** The component takes 27 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: prefix (slot), suffix (slot), addonBefore (slot), addonAfter (slot). _Effort: large._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 28.5 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Input.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["BaseInput"] --> c["Input"]
```

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input: [0.93, 0.50] radius: 8, color: #1a7f37
    Editable: [0.58, 0.47]
    Input.TextArea: [0.58, 0.48]
    TextArea: [0.58, 0.51]
    NzTimePicker: [0.53, 0.42]
    Base: [0.51, 0.36]
    Typography.Paragraph: [0.51, 0.50]
    Typography.Text: [0.51, 0.50]
    Typography.Title: [0.51, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only Editable has a text field that can be disabled. |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only Input.TextArea has a text field that can be disabled. |
| [TextArea](rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only TextArea has a text field that can be disabled. |
| [NzTimePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and change a value. | Only this one has a button that can carry a label. Only NzTimePicker has a list item that can be pressed, and has a text field that can be read-only and show a hint. |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only Base has text that can react to hover and be hidden, and has a text field that can be disabled. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only Typography.Paragraph has text that can react to hover and be hidden, and has a text field that can be disabled. |
| [Typography.Text](../rhodist-pilot-ant-design/antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only Typography.Text has text that can react to hover and be hidden, and has a text field that can be disabled. |
| [Typography.Title](../rhodist-pilot-ant-design/antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can suggest entries, respond to keys and react to focus. Only Typography.Title has text that can react to hover and be hidden, and has a text field that can be disabled. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
