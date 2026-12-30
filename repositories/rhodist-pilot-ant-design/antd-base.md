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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 25 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: actions, title, editable, copyable, type, disabled, ellipsis, shimmer, code, mark, underline, delete, strong, keyboard, italic, component, id, prefixCls, className, rootClassName, style, classNames, styles, children, aria-label, direction, onClick, onMouseEnter, onMouseLeave. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 209.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 511.8 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 77 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 550 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:236`: React Hook useLayoutEffect has a missing dependency: 'prevEditing'
  - `index.tsx:423`: React Hook useMemo has a missing dependency: 'children'
  - `index.tsx:424`: React Hook useMemo has unnecessary dependency: isMergedEllipsis
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 29 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    Prompts: [0.72, 0.66]
    Welcome: [0.71, 0.64]
    Editable: [0.70, 0.66]
    Input.TextArea: [0.70, 0.62]
    TextArea: [0.70, 0.65]
```

The most similar is Typography.Paragraph. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Typography.Paragraph](antd-typography-paragraph.md) | antd | React | 75.5 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Typography.Text](antd-typography-text.md) | antd | React | 75.5 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Typography.Title](antd-typography-title.md) | antd | React | 75.8 | Both are text fields. Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | — |
| [Prompts](../ant-design-x/ant-design-x-prompts.md) | @ant-design/x | React | 77.0 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in Prompts: what it is for. |
| [Welcome](../ant-design-x/ant-design-x-welcome.md) | @ant-design/x | React | 75.6 | Both have an article that can show content, have text that can react to hover, and have a text field that can show content and be disabled. | Not found in Welcome: what it is for. |
| [Editable](antd-editable.md) | antd | React | 77.0 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |
| [Input.TextArea](antd-input-textarea.md) | antd | React | 74.6 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |
| [TextArea](../react-component-input/rc-component-input-textarea.md) | @rc-component/input | React | 76.1 | Both are text fields. Both have a text field that can show content and be disabled, and have a button that can take focus and carry a label. | Only this one has text that can react to hover and be hidden, and has room for content in text. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
