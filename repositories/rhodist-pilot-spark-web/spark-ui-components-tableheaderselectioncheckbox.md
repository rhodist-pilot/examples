---
name: TableHeaderSelectionCheckbox
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableHeaderSelectionCheckbox.tsx
framework: React
written or installed: written
owner: none
score: 64.36
findings:
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - tree shakability
  - usage examples
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TableHeaderSelectionCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableHeaderSelectionCheckbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["TableHeaderSelectionCheckbox"]{1.0000, 0.7500, 0.3571, 0.0000, 0.1667, 1.0000, 0.8819, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 72.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: state. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TableSelectionCheckbox"] --> c["TableHeaderSelectionCheckbox"]
  c --> u0["TableColumnHeader"]
```

**Components built on TableHeaderSelectionCheckbox**

- [TableColumnHeader](spark-ui-components-tablecolumnheader.md)

## Similarity

```mermaid
quadrantChart
    title TableHeaderSelectionCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableHeaderSelectionCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.73, 0.78]
    Code: [0.73, 0.56]
    Dropdown.Value: [0.73, 0.75]
    TableSelectionCheckbox: [0.73, 0.55]
    Text: [0.71, 0.62]
    PriceTag: [0.69, 0.27]
    SingleNumber: [0.69, 0.69]
    SlotMachineNumber: [0.69, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox](spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Dropdown.Value](spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [TableSelectionCheckbox](spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | — |
| [Text](../rhodist-pilot-naive-ui/naive-ui-text.md) | naive-ui | Vue | 71.7 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only Text has room for content. |
| [PriceTag](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. |
