---
name: Editable
repository: rhodist-pilot/ant-design
source: components/typography/Editable.tsx
framework: React
written or installed: written
owner: none
score: 73.89
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - Input.TextArea
  - TextArea
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Editable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Editable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Editable"]{1.0000, 1.0000, 0.4847, 0.2143, 0.8000, 0.5000, 0.8917, 1.0000, 0.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, value, aria-label, onSave, onCancel, onEnd, className, style, direction, maxLength, autoSize, enterIcon, component, classNames, styles. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: enterIcon (slot). Rename them to match. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 137.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 478.6 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Editable.tsx:59`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TextArea"] --> c["Editable"]
  c --> u0["Base"]
```

**Components built on Editable**

- [Base](antd-base.md)

## Similarity

```mermaid
quadrantChart
    title Editable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Editable: [0.93, 0.50] radius: 8, color: #1a7f37
    Input.TextArea: [0.84, 0.51]
    TextArea: [0.84, 0.54]
    Base: [0.70, 0.39]
    Typography.Paragraph: [0.70, 0.53]
    Typography.Text: [0.70, 0.53]
    Typography.Title: [0.70, 0.53]
    Mentions: [0.67, 0.46]
    Input: [0.58, 0.53]
```

The most similar is Input.TextArea. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input.TextArea](antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [Base](antd-base.md) | antd | React | 67.3 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Base has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Paragraph has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Text has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Title has text that can react to hover and be hidden, and has room for content in text. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in Mentions: what it is for. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can be disabled. Only Input has a text field that can suggest entries, respond to keys and react to focus. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
