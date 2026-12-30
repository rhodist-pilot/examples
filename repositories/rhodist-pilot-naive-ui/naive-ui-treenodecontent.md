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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, disabled, checked, selected, onClick, onDragstart, tmNode, nodeProps. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNode. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: onClick, onDragstart, tmNode, nodeProps. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
    FieldLabel: [0.43, 0.79]
    FormLabel: [0.43, 0.62]
    Label: [0.43, 0.70]
    ComboboxInternalDismissButton: [0.37, 0.79]
    Cell: [0.33, 0.49]
    Ellipsis: [0.33, 0.40]
    NPerformantEllipsis: [0.33, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ResizeButton](naive-ui-resizebutton.md) | naive-ui | Vue | 66.9 | Both are text. Both have text that can be pressed. | Only this one can appear only sometimes and show content, and has text that can take drag and drop. |
| [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md) | @base-ui/react | React | 81.8 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only FieldLabel has text that can show content. |
| [FormLabel](../rhodist-pilot-primitives/radix-ui-react-form-formlabel.md) | @radix-ui/react-form | React | 72.0 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only FormLabel has text that can show content. |
| [Label](../rhodist-pilot-primitives/radix-ui-react-label-label.md) | @radix-ui/react-label | React | 76.9 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only Label has text that can show content. |
| [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) | @base-ui/react | React | 81.8 | Both are text. Both can show content, and have text that can be pressed. | Only this one can appear only sometimes, and has text that can take drag and drop. Only ComboboxInternalDismissButton has text that can take focus, carry a label and show content. |
| [Cell](naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has text that can take drag and drop. Only Cell can appear elsewhere on the page, and has text that can react to hover and show content. |
| [Ellipsis](naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has text that can take drag and drop. Only Ellipsis can appear elsewhere on the page, and has text that can react to hover and show content. |
| [NPerformantEllipsis](naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both are text. Both can appear only sometimes and show content, and have text that can be pressed. | Only this one has text that can take drag and drop. Only NPerformantEllipsis can appear elsewhere on the page, and has text that can react to hover and show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
