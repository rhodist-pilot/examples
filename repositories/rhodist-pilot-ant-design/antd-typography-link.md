---
name: Typography.Link
repository: rhodist-pilot/ant-design
source: components/typography/Link.tsx
framework: React
written or installed: written
owner: none
score: 78.01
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
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Typography.Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Typography.Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Typography.Link"]{1.0000, 1.0000, 0.7143, 0.2143, 0.7400, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 28 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ellipsis, actions, title, editable, copyable, type, disabled, shimmer, code, mark, underline, delete, strong, keyboard, italic, component, id, prefixCls, className, rootClassName, style, classNames, styles, children, aria-label, direction, rel, navigate. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 210.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 511.8 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 28 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Base"] --> c["Typography.Link"]
```

## Similarity

```mermaid
quadrantChart
    title Typography.Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Typography.Link: [0.93, 0.50] radius: 8, color: #1a7f37
    Base: [0.67, 0.32]
    Prompts: [0.67, 0.45]
    Typography.Paragraph: [0.67, 0.46]
    Typography.Text: [0.67, 0.46]
    Typography.Title: [0.67, 0.46]
    Welcome: [0.66, 0.46]
    Mentions: [0.51, 0.39]
    Editable: [0.50, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Base](antd-base.md) | antd | React | 67.3 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | This one is a link and Base is a text field. Only this one has a link that can go somewhere. |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one has a link that can go somewhere. Not found in Prompts: what it is for. |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | This one is a link and Typography.Paragraph is a text field. Only this one has a link that can go somewhere. |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | This one is a link and Typography.Text is a text field. Only this one has a link that can go somewhere. |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | This one is a link and Typography.Title is a text field. Only this one has a link that can go somewhere. |
| [Welcome](../ant-design-x/ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Only this one has a link that can go somewhere. Not found in Welcome: what it is for. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has a link that can go somewhere. Not found in Mentions: what it is for. |
| [Editable](antd-editable.md) | antd | React | 73.9 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | This one is a link and Editable is a text field. Only this one has text that can react to hover and be hidden, and has a link that can go somewhere. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
