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
rhodist version: source-42e1f44fabbe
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

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, value, aria-label, onSave, onCancel, onEnd, className, style, direction, maxLength, autoSize, enterIcon, component, classNames, styles. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: enterIcon (slot). _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 137760 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 478.6 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20401 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Editable.tsx:59`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
