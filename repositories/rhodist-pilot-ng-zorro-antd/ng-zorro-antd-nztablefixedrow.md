---
name: NzTableFixedRow
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/table-fixed-row.component.ts
framework: Angular
written or installed: written
owner: none
score: 70.01
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzTableFixedRow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableFixedRow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTableFixedRow"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTableFixedRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableFixedRow: [0.93, 0.50] radius: 8, color: #1a7f37
    TableCell: [0.73, 0.26]
    Td · docs: [0.73, 0.26]
    Td · naive-ui: [0.73, 0.54]
    TableBodyCellRenderer: [0.42, 0.39]
    NzTdAddOn: [0.34, 0.47]
    CdkTextColumn: [0.32, 0.76]
    NzDescriptions: [0.19, 0.52]
    Card: [0.17, 0.86]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableCell](../rhodist-pilot-bits-ui/docs-tablecell.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only this one can appear only sometimes. |
| [Td · docs](../rhodist-pilot-bits-ui/docs-td.md) | docs | Svelte | 55.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only this one can appear only sometimes. |
| [Td · naive-ui](../rhodist-pilot-naive-ui/naive-ui-td.md) | naive-ui | Vue | 72.4 | Both are cells. Both have a cell that can show content, and have room for content in a cell. | Only this one can appear only sometimes. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both are cells. Both can appear only sometimes, and have a cell that can show content. | Only this one has room for content in a cell. Only TableBodyCellRenderer has a cell that can respond to keys, has text that can show content, and has text in a cell. |
| [NzTdAddOn](ng-zorro-antd-nztdaddon.md) | ng-zorro-antd | Angular | 68.0 | Both are cells. Both can appear only sometimes, have a cell that can show content, and have room for content in a cell. | Only NzTdAddOn has text that can change a value, hold a value and carry a label. |
| [CdkTextColumn](../angular-components/angular-cdk-cdktextcolumn.md) | @angular/cdk | Angular | 85.3 | Both have a cell that can show content. | This one is a cell and CdkTextColumn is a column header. Only this one can appear only sometimes, and has room for content in a cell. Only CdkTextColumn has a column header that can show content. |
| [NzDescriptions](ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both can appear only sometimes, and have a cell that can show content. | This one is a cell and NzDescriptions is a table. Only this one has room for content in a cell. Only NzDescriptions has a cell that can span rows or columns, has text that can show content, and has text in a cell. |
| [Card](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content. | Only this one has room for content in a cell and a cell. Only Card has room for content. Not found in Card: what it is for. |
