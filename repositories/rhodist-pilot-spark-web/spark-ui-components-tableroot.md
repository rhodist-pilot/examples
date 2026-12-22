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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, stickyHeader, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 388782 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 51102 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
