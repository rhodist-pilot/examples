---
name: SlotMachineNumber
repository: rhodist-pilot/naive-ui
source: src/_internal/slot-machine/src/SlotMachineNumber.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.23
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SlotMachineNumber

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SlotMachineNumber
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SlotMachineNumber"]{1.0000, 0.9000, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: clsPrefix, value, oldOriginalNumber, newOriginalNumber. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: value. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: value. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["SlotMachineNumber"] --> u0["SlotMachine"]
```

**Components built on SlotMachineNumber**

- [SlotMachine](naive-ui-slotmachine.md)

## Similarity

```mermaid
quadrantChart
    title SlotMachineNumber
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SlotMachineNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.72, 0.23]
    SingleNumber: [0.72, 0.64]
    StatisticNumber: [0.72, 0.64]
    Checkbox: [0.69, 0.73]
    Code: [0.69, 0.51]
    Dropdown.Value: [0.69, 0.70]
    TableHeaderSelectionCheckbox: [0.69, 0.45]
    TableSelectionCheckbox: [0.69, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Checkbox has room for content in text. |
| [Code](naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Code has room for content in text. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Dropdown.Value has room for content in text. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, and have text that can show content. | Only TableHeaderSelectionCheckbox has room for content in text. |
| [TableSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only TableSelectionCheckbox has room for content in text. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
