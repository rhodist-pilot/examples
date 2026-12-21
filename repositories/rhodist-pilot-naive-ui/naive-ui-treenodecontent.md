---
name: TreeNodeContent
repository: rhodist-pilot/naive-ui
source: src/tree/src/TreeNodeContent.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.64
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TreeNodeContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TreeNodeContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TreeNodeContent"]{1.0000, 0.7188, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.5555, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, disabled, checked, selected, onClick, onDragstart, tmNode, nodeProps. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: onClick, onDragstart, tmNode, nodeProps. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["TreeNodeContent"] --> u0["TreeNode"]
```

**Components built on TreeNodeContent**

- [TreeNode](naive-ui-treenode.md)

## Similarity

```mermaid
quadrantChart
    title TreeNodeContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TreeNodeContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ResizeButton: [0.45, 0.54]
    FieldLabel: [0.43, 0.77]
    FormLabel: [0.43, 0.62]
    Label: [0.43, 0.69]
    ComboboxInternalDismissButton: [0.37, 0.79]
    Cell: [0.33, 0.49]
    Ellipsis: [0.33, 0.40]
    NPerformantEllipsis: [0.33, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ResizeButton](naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both are text. Both have text that can be pressed. | Only this one can appear only sometimes and show content, and has text that can take drag and drop. |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 80.7 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only FieldLabel has text that can show content. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only FormLabel has text that can show content. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 75.9 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only Label has text that can show content. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only ComboboxInternalDismissButton has text that can take focus, carry a label and show content. |
| [Cell](naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has text that can take drag and drop. Only Cell can appear elsewhere on the page, and has text that can react to hover and show content. |
| [Ellipsis](naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has text that can take drag and drop. Only Ellipsis can appear elsewhere on the page, and has text that can react to hover and show content. |
| [NPerformantEllipsis](naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both are text. Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has text that can take drag and drop. Only NPerformantEllipsis can appear elsewhere on the page, and has text that can react to hover and show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
