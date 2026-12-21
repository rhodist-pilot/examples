---
name: ResizeButton
repository: rhodist-pilot/naive-ui
source: src/data-table/src/HeaderButton/ResizeButton.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.9
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ResizeButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ResizeButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ResizeButton"]{1.0000, 0.8667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onResizeStart, onResize, onResizeEnd. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 96.8 KB of code from outside its repository, most of it from lodash-es, css-render, evtd. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: onResize. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ResizeButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ResizeButton: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldLabel: [0.63, 0.73]
    FormLabel: [0.63, 0.58]
    Label: [0.63, 0.65]
    TreeNodeContent: [0.45, 0.46]
    ComboboxInternalDismissButton: [0.43, 0.75]
    Cell: [0.36, 0.45]
    Ellipsis: [0.36, 0.36]
    NPerformantEllipsis: [0.36, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 80.7 | Both are text. Both have text that can be pressed. | Only FieldLabel has text that can show content. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both have text that can be pressed. | Only FormLabel has text that can show content. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 75.9 | Both are text. Both have text that can be pressed. | Only Label has text that can show content. |
| [TreeNodeContent](naive-ui-treenodecontent.md) | naive-ui | Vue | 64.6 | Both are text. Both have text that can be pressed. | Only TreeNodeContent can appear only sometimes and show content, and has text that can take drag and drop. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both have text that can be pressed. | Only ComboboxInternalDismissButton has text that can take focus, carry a label and show content. |
| [Cell](naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both have text that can be pressed. | Only Cell can appear elsewhere on the page, and has text that can react to hover and show content. |
| [Ellipsis](naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both have text that can be pressed. | Only Ellipsis can appear elsewhere on the page, and has text that can react to hover and show content. |
| [NPerformantEllipsis](naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both are text. Both have text that can be pressed. | Only NPerformantEllipsis can appear elsewhere on the page, and has text that can react to hover and show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
