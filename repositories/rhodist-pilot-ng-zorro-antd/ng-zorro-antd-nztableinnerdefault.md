---
name: NzTableInnerDefault
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/table-inner-default.component.ts
framework: Angular
written or installed: written
owner: none
score: 68.8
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
  - input documentation
  - pluralization
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzTableInnerDefault

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableInnerDefault
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTableInnerDefault"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tableLayout, listOfColWidth, theadTemplate, contentTemplate, tfootTemplate. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzTableInnerDefault"] --> u0["NzTable"]
```

**Components built on NzTableInnerDefault**

- [NzTable](ng-zorro-antd-nztable.md)

## Similarity

```mermaid
quadrantChart
    title NzTableInnerDefault
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableInnerDefault: [0.93, 0.50] radius: 8, color: #1a7f37
    Table · docs: [0.25, 0.28]
    Table · docs: [0.25, 0.28]
    Table · naive-ui: [0.25, 0.54]
    NzTableContent: [0.21, 0.51]
    Descriptions · antd: [0.20, 0.71]
    Descriptions · naive-ui: [0.19, 0.46]
    NzDescriptions: [0.19, 0.54]
    TableRoot: [0.17, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Table · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-markdown-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table. | Only Table · docs has a table that can show content, and has room for content in a table. |
| [Table · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-table-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table. | Only Table · docs has a table that can show content, and has room for content in a table. |
| [Table · naive-ui](../rhodist-pilot-naive-ui/naive-ui-table.md) | naive-ui | Vue | 71.1 | Both are tables. Both have a table. | Only Table · naive-ui has a table that can show content, and has room for content in a table. |
| [NzTableContent](ng-zorro-antd-nztablecontent.md) | ng-zorro-antd | Angular | 69.7 | Both are tables. Both have a table. | Only NzTableContent has a table that can show content, has a row group that can show content, and has room for content in a table. |
| [Descriptions · antd](../rhodist-pilot-ant-design/antd-descriptions.md) | antd | React | 81.7 | Both are tables. Both have a table. | Only Descriptions · antd has text that can show content, and has text in a row and a row group in a table. |
| [Descriptions · naive-ui](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both are tables. Both have a table. | Only Descriptions · naive-ui has a row that can show content, and has a cell in a row and a row group in a table. |
| [NzDescriptions](ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both are tables. Both have a table. | Only NzDescriptions has a cell that can span rows or columns and show content, and has text that can show content. |
| [TableRoot](../rhodist-pilot-spark-web/spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both are tables. Both have a table. | Only TableRoot has a row that can take focus and be pressed, and has a cell that can span rows or columns. |
