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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: bordered, size, status, rootClassName, variant, classNames, styles, prefixCls, disabled, allowClear, className, style, showCount, onMouseDown, onResize. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 121795 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 469.5 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 17882 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    Editable: [0.84, 0.49]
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
| [Editable](antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | — |
| [Base](antd-base.md) | antd | React | 67.3 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Base has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Paragraph has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Text has text that can react to hover and be hidden, and has room for content in text. |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only Typography.Title has text that can react to hover and be hidden, and has room for content in text. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Not found in Mentions: what it is for. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a button that can take focus and carry a label, and have a text field that can change a value and hold a value. | Only this one has a text field that can be disabled. Only Input has a text field that can suggest entries, respond to keys and react to focus. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
