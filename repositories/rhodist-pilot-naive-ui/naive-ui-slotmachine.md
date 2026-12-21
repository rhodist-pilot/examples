---
name: SlotMachine
repository: rhodist-pilot/naive-ui
source: src/_internal/slot-machine/src/SlotMachine.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.44
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SlotMachine

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SlotMachine
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SlotMachine"]{1.0000, 1.0000, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, value, max, appeared. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 20.2 KB of code from outside its repository, most of it from css-render, @css-render/plugin-bem, @emotion/hash. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 17550 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NFadeInExpandTransition"] --> c["SlotMachine"]
  p1["SlotMachineNumber"] --> c
  p2["TransitionGroup"] --> c
  c --> u0["Badge"]
```

**Components built on SlotMachine**

- [Badge](naive-ui-badge.md)

## Similarity

```mermaid
quadrantChart
    title SlotMachine
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SlotMachine: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.39, 0.68]
    Code: [0.39, 0.46]
    Dropdown.Value: [0.39, 0.65]
    PriceTag: [0.39, 0.17]
    SingleNumber: [0.39, 0.59]
    SlotMachineNumber: [0.39, 0.45]
    StatisticNumber: [0.39, 0.59]
    TableHeaderSelectionCheckbox: [0.39, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [Code](naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [SlotMachineNumber](naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can work in a form. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
