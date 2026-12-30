---
name: TableCell
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/ui/table/table-cell.svelte
framework: Svelte
written or installed: written
owner: none
score: 55.42
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - Td · docs
  - Td · naive-ui
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TableCell

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableCell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TableCell"]{1.0000, 0.2000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: class, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: class, children. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Bundle size.** The component's code is 101.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 106.5 KB of code from outside its repository, mostly from tailwind-merge, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 9.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TableCell
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableCell: [0.93, 0.50] radius: 8, color: #1a7f37
    Td · docs: [0.79, 0.50]
    Td · naive-ui: [0.79, 0.78]
    NzTableFixedRow: [0.73, 0.74]
    TableBodyCellRenderer: [0.38, 0.63]
    CdkTextColumn: [0.34, 0.97]
    NzTdAddOn: [0.33, 0.71]
    NzDescriptions: [0.16, 0.76]
    Heatmap: [0.13, 0.62]
```

The most similar is Td · docs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Td · docs](docs-td.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | — |
| [Td · naive-ui](../rhodist-pilot-naive-ui/naive-ui-td.md) | naive-ui | Vue | 72.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | — |
| [NzTableFixedRow](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only NzTableFixedRow can appear only sometimes. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both are cells. Both have a cell that can show content. | Only this one has room for content in a cell. Only TableBodyCellRenderer has a cell that can respond to keys, has text that can show content, and has text in a cell. |
| [CdkTextColumn](../angular-components/angular-cdk-cdktextcolumn.md) | @angular/cdk | Angular | 85.3 | Both have a cell that can show content. | This one is a cell and CdkTextColumn is a column header. Only this one has room for content in a cell. Only CdkTextColumn has a column header that can show content. |
| [NzTdAddOn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only NzTdAddOn has text that can change a value, hold a value and carry a label. |
| [NzDescriptions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both have a cell that can show content. | This one is a cell and NzDescriptions is a table. Only this one has room for content in a cell. Only NzDescriptions has a cell that can span rows or columns, has text that can show content, and has text in a cell. |
| [Heatmap](../rhodist-pilot-naive-ui/naive-ui-heatmap.md) | naive-ui | Vue | 62.3 | Both have a cell that can show content, and have room for content in a cell. | Only this one has a cell. Only Heatmap can appear elsewhere on the page, and has a column header that can span rows or columns and show content. Not found in Heatmap: what it is for. |
