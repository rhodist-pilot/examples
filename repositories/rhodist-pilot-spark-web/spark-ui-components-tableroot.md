---
name: TableRoot
repository: rhodist-pilot/spark-web
source: packages/components/src/table/internal/TableRoot.tsx
framework: React
written or installed: written
owner: none
score: 65.52
findings:
  - component description
  - edge case coverage
  - element access
  - error containment
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - small dependency tree
  - state coverage
  - test existence
  - tree shakability
  - usage examples
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TableRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TableRoot"]{1.0000, 1.0000, 0.6667, 0.1429, 0.0000, 0.1667, 1.0000, 0.8819, 0.8000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, stickyHeader, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 388.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 51.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `TableRoot.tsx:110`: Interactive elements should not be assigned non-interactive roles.

### Impact

```mermaid
flowchart LR
  p0["TableBodyRowRenderer"] --> c["TableRoot"]
  p1["TableHeaderRowRenderer"] --> c
  p2["TableKeyboardModeContext"] --> c
  c --> u0["Table.Grid"]
```

**Components built on TableRoot**

- [Table.Grid](spark-ui-components-table-grid.md)

## Similarity

```mermaid
quadrantChart
    title TableRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    Table.Grid: [0.74, 0.50]
    NzDescriptions: [0.39, 0.60]
    TableHeaderRowRenderer: [0.38, 0.30]
    TableColumnHeader: [0.37, 0.49]
    TableBodyRowRenderer: [0.30, 0.28]
    Mentions: [0.24, 0.60]
    Descriptions · naive-ui: [0.23, 0.51]
    Descriptions · antd: [0.23, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Table.Grid](spark-ui-components-table-grid.md) | @spark-ui/components | React | 65.8 | Both have a row that can take focus and be pressed, and have a cell that can span rows or columns and respond to keys. | Only Table.Grid has room for content. Not found in Table.Grid: what it is for. |
| [NzDescriptions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both are tables. Both have a cell that can span rows or columns and show content, have text that can show content, and have text in a cell. | Only this one has a row that can take focus and be pressed, and has a cell that can respond to keys. |
| [TableHeaderRowRenderer](spark-ui-components-tableheaderrowrenderer.md) | @spark-ui/components | React | 53.5 | Both have a column header that can respond to keys, have a button that can respond to keys, and have a text field that can be disabled and change a value. | This one is a table and TableHeaderRowRenderer is a row. Only this one has a row that can take focus and be pressed, and has a cell that can span rows or columns. |
| [TableColumnHeader](spark-ui-components-tablecolumnheader.md) | @spark-ui/components | React | 65.1 | Both have a column header that can respond to keys, have a button that can respond to keys, and have a text field that can be disabled and change a value. | This one is a table and TableColumnHeader is a column header. Only this one has a row that can take focus and be pressed, and has a cell that can span rows or columns. |
| [TableBodyRowRenderer](spark-ui-components-tablebodyrowrenderer.md) | @spark-ui/components | React | 52.3 | Both have a row that can take focus and be pressed, and have a cell that can respond to keys and show content. | This one is a table and TableBodyRowRenderer is a row. Only this one has a cell that can span rows or columns, has a column header that can respond to keys, and has a button that can respond to keys. |
| [Mentions](../react-component-mentions/rc-component-mentions-mentions.md) | @rc-component/mentions | React | 71.4 | Both have a text field that can be disabled, change a value and hold a value, and have text that can show content. | Only this one has a row that can take focus and be pressed, and has a cell that can span rows or columns. Only Mentions has a text field that can show content, and has a button that can take focus and carry a label. Not found in Mentions: what it is for. |
| [Descriptions · naive-ui](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both are tables. Both have a cell in a row, a row group in a table, a table and a row in a row group. | Only this one has a row that can take focus and be pressed, and has a cell that can span rows or columns. Only Descriptions · naive-ui has a row that can show content. |
| [Descriptions · antd](../rhodist-pilot-ant-design/antd-descriptions.md) | antd | React | 81.7 | Both are tables. Both have text that can show content, and have a row group in a table, a table and a row in a row group. | Only this one has a row that can take focus and be pressed, and has a cell that can span rows or columns. Only Descriptions · antd has text in a row. |
