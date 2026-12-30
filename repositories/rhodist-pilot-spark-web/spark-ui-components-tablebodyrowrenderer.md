---
name: TableBodyRowRenderer
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableBodyRowRenderer.tsx
framework: React
written or installed: written
owner: none
score: 52.31
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - input documentation
  - labels from page
  - pluralization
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

# TableBodyRowRenderer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableBodyRowRenderer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TableBodyRowRenderer"]{0.5000, 1.0000, 0.7500, 0.1429, 0.0000, 0.1667, 1.0000, 0.8819, 0.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: item, state, resizeState. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 234.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 31.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["TableBodyCellRenderer"] --> c["TableBodyRowRenderer"]
  c --> u0["TableRoot"]
```

**Components built on TableBodyRowRenderer**

- [TableRoot](spark-ui-components-tableroot.md)

## Similarity

```mermaid
quadrantChart
    title TableBodyRowRenderer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableBodyRowRenderer: [0.93, 0.50] radius: 8, color: #1a7f37
    TableBodyCellRenderer: [0.38, 0.68]
    TableRoot: [0.30, 0.72]
    Table.Grid: [0.30, 0.72]
    Row: [0.26, 0.83]
    CollapsePanel: [0.25, 0.81]
    TableHeaderRowRenderer: [0.25, 0.52]
    NzTrMeasure: [0.24, 0.72]
    ColorPickerSwatches: [0.23, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableBodyCellRenderer](spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both have a cell that can respond to keys and show content, have text that can show content, and have text in a cell. | This one is a row and TableBodyCellRenderer is a cell. Only this one has a row that can take focus and be pressed, and has a cell in a row. |
| [TableRoot](spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both have a row that can take focus and be pressed, and have a cell that can respond to keys and show content. | This one is a row and TableRoot is a table. Only TableRoot has a cell that can span rows or columns, has a column header that can respond to keys, and has a button that can respond to keys. |
| [Table.Grid](spark-ui-components-table-grid.md) | @spark-ui/components | React | 65.8 | Both have a row that can take focus and be pressed, and have a cell that can respond to keys and show content. | Only this one has a row. Only Table.Grid has a cell that can span rows or columns, has a column header that can respond to keys, and has a button that can respond to keys. Not found in Table.Grid: what it is for. |
| [Row](../rhodist-pilot-ant-design/antd-components-descriptions-row-row.md) | antd | React | 72.4 | Both are rows. Both can appear only sometimes, have text that can show content, and have a row. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. Only Row has text in a row. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can respond to keys, take focus and be pressed, and have text that can show content. | Only CollapsePanel has text that can respond to keys, take focus and be pressed. Not found in CollapsePanel: what it is for. |
| [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) | @spark-ui/components | React | 53.5 | Both are rows. Both can respond to keys and appear only sometimes, have text that can show content, and have a row. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. Only TableHeaderRowRenderer has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. |
| [NzTrMeasure](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztrmeasure.md) | ng-zorro-antd | Angular | 65.6 | Both are rows. Both have a cell in a row and a row. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. |
| [ColorPickerSwatches](../rhodist-pilot-naive-ui/naive-ui-colorpickerswatches.md) | naive-ui | Vue | 58.7 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only this one has a cell that can show content, has text that can show content, and has text in a cell. Not found in ColorPickerSwatches: what it is for. |
