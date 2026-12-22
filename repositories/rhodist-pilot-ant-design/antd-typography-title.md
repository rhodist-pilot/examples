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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 25 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: level, actions, title, editable, copyable, type, disabled, ellipsis, shimmer, code, mark, underline, delete, keyboard, italic, component, id, prefixCls, className, rootClassName, style, classNames, styles, children, aria-label, direction. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 210645 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30645 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 511.8 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 26 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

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
