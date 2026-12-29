---
name: TableBodyCellRenderer
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableBodyCellRenderer.tsx
framework: React
written or installed: written
owner: none
score: 63.12
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - simple functions
  - small dependency tree
  - state coverage
  - style overrides
  - test existence
  - tree shakability
  - usage examples
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TableBodyCellRenderer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableBodyCellRenderer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["TableBodyCellRenderer"]{1.0000, 0.7500, 0.1429, 0.0000, 0.1667, 0.9625, 0.8819, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: cell, state, resizeState. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 194.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 25.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TableSelectionCheckbox"] --> c["TableBodyCellRenderer"]
  c --> u0["TableBodyRowRenderer"]
```

**Components built on TableBodyCellRenderer**

- [TableBodyRowRenderer](spark-ui-components-tablebodyrowrenderer.md)

## Similarity

```mermaid
quadrantChart
    title TableBodyCellRenderer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableBodyCellRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFixedRow: [0.42, 0.61]
    TableCell: [0.38, 0.37]
    Td · docs: [0.38, 0.37]
    Td · naive-ui: [0.38, 0.66]
    TableBodyRowRenderer: [0.38, 0.32]
    NzTdAddOn: [0.37, 0.58]
    Accordion: [0.30, 0.65]
    Calendar: [0.30, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTableFixedRow](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both are cells. Both can appear only sometimes, and have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only NzTableFixedRow has room for content in a cell. |
| [TableCell](../rhodist-pilot-bits-ui/docs-tablecell.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only TableCell has room for content in a cell. |
| [Td · docs](../rhodist-pilot-bits-ui/docs-td.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only Td · docs has room for content in a cell. |
| [Td · naive-ui](../rhodist-pilot-naive-ui/naive-ui-td.md) | naive-ui | Vue | 72.4 | Both are cells. Both have a cell that can show content. | Only this one has a cell that can respond to keys, has text that can show content, and has text in a cell. Only Td · naive-ui has room for content in a cell. |
| [TableBodyRowRenderer](spark-ui-components-tablebodyrowrenderer.md) | @spark-ui/components | React | 52.3 | Both have a cell that can respond to keys and show content, have text that can show content, and have text in a cell. | This one is a cell and TableBodyRowRenderer is a row. Only TableBodyRowRenderer has a row that can take focus and be pressed, and has a cell in a row. |
| [NzTdAddOn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both are cells. Both have a cell that can show content, have text that can show content, and have text in a cell. | Only this one has a cell that can respond to keys. Only NzTdAddOn has text that can change a value, hold a value and carry a label. |
| [Accordion](../rhodist-pilot-primitives/radix-ui-react-accordion-accordion.md) | @radix-ui/react-accordion | React | 72.0 | Both can respond to keys, appear only sometimes and show content. | Only this one has text in a cell and room for content in text. Not found in Accordion: what it is for. |
| [Calendar](../rhodist-pilot-bits-ui/bits-ui-calendar.md) | bits-ui | Svelte | 69.0 | Both can respond to keys, appear only sometimes and show content. | Only this one has text in a cell. Only Calendar has room for content. Not found in Calendar: what it is for. |
