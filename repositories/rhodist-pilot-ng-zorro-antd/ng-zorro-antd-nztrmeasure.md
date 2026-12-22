---
name: NzTrMeasure
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/tr-measure.component.ts
framework: Angular
written or installed: written
owner: none
score: 65.59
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
  - interaction tests
  - loading state handling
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

# NzTrMeasure

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTrMeasure
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTrMeasure"]{1.0000, 1.0000, 0.0000, 0.3077, 0.5952, 0.9167, 1.0000, 0.0000, 0.4000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listOfMeasureColumn, onListOfAutoWidth. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTrMeasure
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTrMeasure: [0.93, 0.50] radius: 8, color: #1a7f37
    TableBodyRowRenderer: [0.24, 0.28]
    CdkFooterRow: [0.22, 0.68]
    CdkHeaderRow: [0.22, 0.68]
    CdkRow: [0.22, 0.68]
    ComboboxRow: [0.22, 0.82]
    TableRow: [0.21, 0.33]
    Tr · docs: [0.21, 0.33]
    Tr · naive-ui: [0.21, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableBodyRowRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodyrowrenderer.md) | @spark-ui/components | React | 52.3 | Both are rows. Both have a cell in a row and a row. | Only TableBodyRowRenderer has a row that can take focus and be pressed, and has a cell that can respond to keys. |
| [CdkFooterRow](../angular-components/angular-cdk-cdkfooterrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row. | Only this one has a cell in a row. Only CdkFooterRow has a row that can show content. |
| [CdkHeaderRow](../angular-components/angular-cdk-cdkheaderrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row. | Only this one has a cell in a row. Only CdkHeaderRow has a row that can show content. |
| [CdkRow](../angular-components/angular-cdk-cdkrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row. | Only this one has a cell in a row. Only CdkRow has a row that can show content. |
| [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md) | @base-ui/react | React | 85.0 | Both are rows. Both have a row. | Only this one has a cell in a row. Only ComboboxRow has a row that can show content. |
| [TableRow](../rhodist-pilot-bits-ui/docs-tablerow.md) | docs | Svelte | 55.4 | Both are rows. Both have a row. | Only this one has a cell in a row. Only TableRow has a row that can show content, and has room for content in a row. |
| [Tr · docs](../rhodist-pilot-bits-ui/docs-tr.md) | docs | Svelte | 55.4 | Both are rows. Both have a row. | Only this one has a cell in a row. Only Tr · docs has a row that can show content, and has room for content in a row. |
| [Tr · naive-ui](../rhodist-pilot-naive-ui/naive-ui-tr.md) | naive-ui | Vue | 72.4 | Both are rows. Both have a row. | Only this one has a cell in a row. Only Tr · naive-ui has a row that can show content, and has room for content in a row. |
