---
name: Typography.Title
repository: rhodist-pilot/ant-design
source: components/typography/Title.tsx
framework: React
written or installed: written
owner: none
score: 75.76
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Base
  - Typography.Paragraph
  - Typography.Text
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Typography.Title

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Typography.Title
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Typography.Title"]{1.0000, 0.7200, 0.2143, 0.7400, 0.5000, 1.0000, 1.0000, 1.0000, 0.0385, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 25 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: level, actions, title, editable, copyable, type, disabled, ellipsis, shimmer, code, mark, underline, delete, keyboard, italic, component, id, prefixCls, className, rootClassName, style, classNames, styles, children, aria-label, direction. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 210.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 511.8 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 26 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Base"] --> c["Typography.Title"]
  c --> u0["Placeholder"]
  c --> u1["Prompts"]
  c --> u2["Welcome"]
```

**Components built on Typography.Title**

- [Placeholder](../ant-design-x/ant-design-x-placeholder.md)
- [Prompts](../ant-design-x/ant-design-x-prompts.md)
- [Welcome](../ant-design-x/ant-design-x-welcome.md)

## Similarity

```mermaid
quadrantChart
    title Typography.Title
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Typography.Title: [0.93, 0.50] radius: 8, color: #1a7f37
    Base: [0.88, 0.36]
    Typography.Paragraph: [0.88, 0.50]
    Typography.Text: [0.88, 0.50]
    Prompts: [0.72, 0.48]
    Welcome: [0.71, 0.50]
    Editable: [0.70, 0.47]
    Input.TextArea: [0.70, 0.48]
    TextArea: [0.70, 0.51]
```

The most similar is Base. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Base](antd-base.md) | antd | React | 67.3 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in Prompts: what it is for. |
| [Welcome](../ant-design-x/ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in Welcome: what it is for. |
| [Editable](antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |
| [Input.TextArea](antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
