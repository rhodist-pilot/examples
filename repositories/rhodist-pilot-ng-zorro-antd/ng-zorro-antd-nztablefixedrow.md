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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
