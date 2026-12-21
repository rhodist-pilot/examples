---
name: TextArea
repository: react-component/input
source: es/TextArea.js
framework: React
written or installed: installed
owner: none
score: 76.07
findings:
  - component description
  - composed content
  - few inputs
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - tree shakability
very similar components:
  - Editable
  - Input.TextArea
component version: 1.4.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TextArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TextArea"]{1.0000, 1.0000, 0.7232, 0.0000, 0.6667, 0.9125, 1.0000, 0.4000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, prefixCls, className, style, autoSize, onPressEnter, onResize, classNames, styles, defaultValue, onFocus, onBlur, onChange, allowClear, maxLength, onCompositionStart, onCompositionEnd, suffix, showCount, count, disabled, hidden, onClear, readOnly, onKeyDown. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 15 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 48.1 KB of code from outside its repository, most of it from @rc-component/util, react-is, @rc-component/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `TextArea.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["BaseInput"] --> c["TextArea"]
  p1["ResizableTextArea"] --> c
  c --> u0["Input.TextArea"]
  c --> u1["Mentions"]
```

**Components built on TextArea**

- [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md)
- [Mentions](../react-component-mentions/rc-component-mentions-mentions.md)

## Similarity

```mermaid
quadrantChart
    title TextArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    Editable: [0.84, 0.46]
    Input.TextArea: [0.84, 0.48]
    Base: [0.70, 0.35]
    Typography.Paragraph: [0.70, 0.49]
    Typography.Text: [0.70, 0.49]
    Typography.Title: [0.70, 0.49]
    Mentions: [0.67, 0.42]
    Input: [0.58, 0.49]
```

The most similar is Editable. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Editable](../rhodist-pilot-ant-design/antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [Input.TextArea](../rhodist-pilot-ant-design/antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [Base](../rhodist-pilot-ant-design/antd-base.md) | antd | React | 67.3 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Base has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Paragraph](../rhodist-pilot-ant-design/antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Paragraph has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Text](../rhodist-pilot-ant-design/antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Text has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Title](../rhodist-pilot-ant-design/antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Title has text that can react to hover and be hidden, and has room for content in text. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in Mentions: what it is for. |
| [Input](rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can be disabled. Only Input has a text field that can suggest entries, respond to keys and react to focus. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
