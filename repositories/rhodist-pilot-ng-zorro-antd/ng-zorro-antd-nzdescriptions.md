---
name: NzDescriptions
repository: rhodist-pilot/ng-zorro-antd
source: components/descriptions/descriptions.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 71.31
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzDescriptions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzDescriptions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzDescriptions"]{1.0000, 0.9762, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.8000, 0.3428, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzBordered, nzLayout, nzColumn, nzSize, nzTitle, nzExtra, nzColon. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 49.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzDescriptions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzDescriptions: [0.93, 0.50] radius: 8, color: #1a7f37
    TableRoot: [0.39, 0.40]
    Descriptions · antd: [0.34, 0.67]
    Heatmap: [0.34, 0.35]
    Descriptions · naive-ui: [0.31, 0.42]
    Table.Grid: [0.23, 0.41]
    NzTableContent: [0.23, 0.47]
    TableBodyCellRenderer: [0.21, 0.36]
    NzTableFixedRow: [0.19, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableRoot](../rhodist-pilot-spark-web/spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both are tables. Both have a cell that can span rows or columns and show content, have text that can show content, and have text in a cell. | Only TableRoot has a row that can take focus and be pressed, and has a cell that can respond to keys. |
| [Descriptions · antd](../rhodist-pilot-ant-design/antd-descriptions.md) | antd | React | 81.7 | Both are tables. Both have text that can show content, and have a row group in a table, a table and a row in a row group. | Only this one has a cell that can span rows or columns and show content, and has text in a cell. Only Descriptions · antd has text in a row. |
| [Heatmap](../rhodist-pilot-naive-ui/naive-ui-heatmap.md) | naive-ui | Vue | 62.3 | Both can span rows or columns, have a cell that can show content, have text that can show content, and have a cell in a row. | Only this one has a cell that can span rows or columns, and has text in a cell. Only Heatmap can appear elsewhere on the page, and has a column header that can span rows or columns and show content. Not found in Heatmap: what it is for. |
| [Descriptions · naive-ui](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both are tables. Both have a cell in a row, a row group in a table, a table and a row in a row group. | Only this one has a cell that can span rows or columns and show content, and has text that can show content. Only Descriptions · naive-ui has a row that can show content. |
| [Table.Grid](../rhodist-pilot-spark-web/spark-ui-components-table-grid.md) | @spark-ui/components | React | 65.8 | Both have a cell that can span rows or columns and show content, have text that can show content, and have text in a cell. | Only Table.Grid has a row that can take focus and be pressed, and has a cell that can respond to keys. Not found in Table.Grid: what it is for. |
| [NzTableContent](ng-zorro-antd-nztablecontent.md) | ng-zorro-antd | Angular | 69.7 | Both are tables. Both can appear only sometimes and show content, and have a row group in a table and a table. | Only this one has a cell that can span rows or columns and show content, and has text that can show content. Only NzTableContent has a table that can show content, has a row group that can show content, and has room for content in a table. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both have a cell that can show content, have text that can show content, and have text in a cell. | This one is a table and TableBodyCellRenderer is a cell. Only this one has a cell that can span rows or columns, and has a cell in a row and a row group in a table. Only TableBodyCellRenderer has a cell that can respond to keys, and has room for content in text. |
| [NzTableFixedRow](ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both can appear only sometimes, and have a cell that can show content. | This one is a table and NzTableFixedRow is a cell. Only this one has a cell that can span rows or columns, has text that can show content, and has text in a cell. Only NzTableFixedRow has room for content in a cell. |
