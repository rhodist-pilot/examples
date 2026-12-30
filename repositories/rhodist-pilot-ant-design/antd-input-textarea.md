---
name: Input.TextArea
repository: rhodist-pilot/ant-design
source: components/input/TextArea.tsx
framework: React
written or installed: written
owner: none
score: 74.62
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - ssr compatibility
  - usage examples
  - usage guidance
very similar components:
  - Editable
  - TextArea
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Input.TextArea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input.TextArea
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Input.TextArea"]{1.0000, 0.7628, 0.2143, 0.9385, 0.5000, 0.9625, 1.0000, 0.2667, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: bordered, size, status, rootClassName, variant, classNames, styles, prefixCls, disabled, allowClear, className, style, showCount, onMouseDown, onResize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 121.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 469.5 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 17.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcTextArea"] --> c["Input.TextArea"]
  c --> u0["Editable"]
```

**Components built on Input.TextArea**

- [Editable](antd-editable.md)

## Similarity

```mermaid
quadrantChart
    title Input.TextArea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input.TextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    Editable: [0.84, 0.54]
    TextArea: [0.84, 0.52]
    Base: [0.70, 0.38]
    Typography.Paragraph: [0.70, 0.51]
    Typography.Text: [0.70, 0.51]
    Typography.Title: [0.70, 0.52]
    Mentions: [0.67, 0.45]
    Input: [0.58, 0.52]
```

The most similar is Editable. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Editable](antd-editable.md) | antd | React | 77.0 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [Base](antd-base.md) | antd | React | 67.3 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Base has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Paragraph has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Text has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Title has text that can react to hover and be hidden, and has room for content in text. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in Mentions: what it is for. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can be disabled. Only Input has a text field that can suggest entries, respond to keys and react to focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
