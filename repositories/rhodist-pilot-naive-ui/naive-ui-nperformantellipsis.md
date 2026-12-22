---
name: NPerformantEllipsis
repository: rhodist-pilot/naive-ui
source: src/ellipsis/src/PerformantEllipsis.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.03
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Cell
  - Ellipsis
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NPerformantEllipsis

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NPerformantEllipsis
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NPerformantEllipsis"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 100155 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 14404 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 247.3 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Ellipsis"] --> c["NPerformantEllipsis"]
  c --> u0["Cell"]
```

**Components built on NPerformantEllipsis**

- [Cell](naive-ui-cell.md)

## Similarity

```mermaid
quadrantChart
    title NPerformantEllipsis
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NPerformantEllipsis: [0.93, 0.50] radius: 8, color: #1a7f37
    Cell: [0.87, 0.40]
    Ellipsis: [0.87, 0.31]
    Group: [0.59, 0.59]
    Transfer.List: [0.59, 0.58]
    Checkbox: [0.56, 0.67]
    ContextMenuTrigger: [0.54, 0.60]
    Radio: [0.47, 0.68]
    RadioButton: [0.47, 0.61]
```

The most similar is Cell. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Cell](naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both can appear elsewhere on the page, and have text that can react to hover, be pressed and show content. | — |
| [Ellipsis](naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both can appear elsewhere on the page, and have text that can react to hover, be pressed and show content. | — |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can appear elsewhere on the page. Not found in Group: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can appear elsewhere on the page. Not found in Transfer.List: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can appear elsewhere on the page, and has room for content. Not found in Checkbox: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can appear elsewhere on the page, and has room for content in text. Not found in ContextMenuTrigger: what it is for. |
| [Radio](../rhodist-pilot-ant-design/antd-radio.md) | antd | React | 80.8 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can appear elsewhere on the page, and has room for content. Only Radio has text that can carry a label. Not found in Radio: what it is for. |
| [RadioButton](../rhodist-pilot-ant-design/antd-radiobutton.md) | antd | React | 76.6 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only this one can appear elsewhere on the page, and has room for content. Only RadioButton has text that can carry a label. Not found in RadioButton: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
