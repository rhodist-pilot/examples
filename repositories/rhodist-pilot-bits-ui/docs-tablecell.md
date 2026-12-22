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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: class, children. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Bundle size.** The raw bundle is 101118 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9008 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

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
