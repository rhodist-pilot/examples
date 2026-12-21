---
name: Base
repository: rhodist-pilot/ant-design
source: components/typography/Base/index.tsx
framework: React
written or installed: written
owner: none
score: 67.25
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Typography.Paragraph
  - Typography.Text
  - Typography.Title
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Base

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Base
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Base"]{1.0000, 1.0000, 0.7143, 0.2143, 0.0000, 0.5000, 0.5972, 1.0000, 1.0000, 0.1379, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 25 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: actions, title, editable, copyable, type, disabled, ellipsis, shimmer, code, mark, underline, delete, strong, keyboard, italic, component, id, prefixCls, className, rootClassName, style, classNames, styles, children, aria-label, direction, onClick, onMouseEnter, onMouseLeave. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 209927 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30557 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 511.8 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 77. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 550 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:236`: React Hook useLayoutEffect has a missing dependency: 'prevEditing'
  - `index.tsx:423`: React Hook useMemo has a missing dependency: 'children'
  - `index.tsx:424`: React Hook useMemo has unnecessary dependency: isMergedEllipsis
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 29 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Editable"] --> c["Base"]
  p1["Ellipsis"] --> c
  p2["EllipsisTooltip"] --> c
  p3["InternalTypography"] --> c
  p4["ResizeObserver"] --> c
  c --> u0["Typography.Link"]
  c --> u1["Typography.Paragraph"]
  c --> u2["Typography.Text"]
  c --> u3["Typography.Title"]
```

**Components built on Base**

- [Typography.Link](antd-typography-link.md)
- [Typography.Paragraph](antd-typography-paragraph.md)
- [Typography.Text](antd-typography-text.md)
- [Typography.Title](antd-typography-title.md)

## Similarity

```mermaid
quadrantChart
    title Base
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Base: [0.93, 0.50] radius: 8, color: #1a7f37
    Typography.Paragraph: [0.88, 0.64]
    Typography.Text: [0.88, 0.64]
    Typography.Title: [0.88, 0.64]
    Prompts: [0.72, 0.63]
    Welcome: [0.71, 0.64]
    Editable: [0.70, 0.61]
    Input.TextArea: [0.70, 0.62]
    TextArea: [0.70, 0.65]
```

The most similar is Typography.Paragraph. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 74.8 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in Prompts: what it is for. |
| [Welcome](../ant-design-x/ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in Welcome: what it is for. |
| [Editable](antd-editable.md) | antd | React | 73.9 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |
| [Input.TextArea](antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
