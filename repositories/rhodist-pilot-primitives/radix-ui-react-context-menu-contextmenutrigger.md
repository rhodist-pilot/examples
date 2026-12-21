---
name: ContextMenuTrigger
repository: rhodist-pilot/primitives
source: packages/react/context-menu/src/context-menu.tsx
framework: React
written or installed: written
owner: none
score: 75.08
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ContextMenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ContextMenuTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuTrigger"]{1.0000, 0.9000, 0.0714, 0.7400, 0.7857, 0.8642, 1.0000, 0.5000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: disabled, \_\_scopeContextMenu. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 444 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `context-menu.tsx:276`: Using a spread operator here creates a new object unnecessarily.
  - `context-menu.tsx:527`: Using a spread operator here creates a new object unnecessarily.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MenuPrimitive.Anchor"] --> c["ContextMenuTrigger"]
  p1["Primitive.span"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ContextMenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ContextMenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.58, 0.58]
    Group: [0.57, 0.50]
    Transfer.List: [0.57, 0.50]
    Cell: [0.54, 0.32]
    Ellipsis: [0.54, 0.22]
    NPerformantEllipsis: [0.54, 0.42]
    Radio: [0.46, 0.59]
    RadioButton: [0.46, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Checkbox has room for content in text. Not found in either: what it is for. |
| [Group](../rhodist-pilot-ant-design/antd-components-checkbox-group-group.md) | antd | React | 75.3 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Group has room for content in text and room for content. Not found in either: what it is for. |
| [Transfer.List](../rhodist-pilot-ant-design/antd-transfer-list.md) | antd | React | 74.9 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Transfer.List has room for content in text and room for content. Not found in either: what it is for. |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Cell can appear elsewhere on the page, and has room for content in text. Not found in this one: what it is for. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Ellipsis can appear elsewhere on the page, and has room for content in text. Not found in this one: what it is for. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only NPerformantEllipsis can appear elsewhere on the page, and has room for content in text. Not found in this one: what it is for. |
| [Radio](../rhodist-pilot-ant-design/antd-radio.md) | antd | React | 80.8 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only Radio has text that can carry a label, and has room for content in text. Not found in either: what it is for. |
| [RadioButton](../rhodist-pilot-ant-design/antd-radiobutton.md) | antd | React | 76.6 | Both can appear only sometimes, and have text that can react to hover, be pressed and show content. | Only RadioButton has text that can carry a label, and has room for content in text. Not found in either: what it is for. |
