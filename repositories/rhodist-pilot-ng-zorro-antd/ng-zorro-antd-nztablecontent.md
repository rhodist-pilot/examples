---
name: NzTableContent
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/table-content.component.ts
framework: Angular
written or installed: written
owner: none
score: 69.67
findings:
  - accessibility tests
  - changelog
  - component description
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
rhodist version: source-104857db1256
---

# NzTableContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTableContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTableContent"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tableLayout, theadTemplate, contentTemplate, tfootTemplate, listOfColWidth, scrollX. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzTableContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTableContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Table · docs: [0.52, 0.26]
    Table · docs: [0.52, 0.26]
    Table · naive-ui: [0.52, 0.52]
    NzTableInnerScroll: [0.31, 0.42]
    CdkTable: [0.30, 0.79]
    NzTfootSummary: [0.30, 0.61]
    CalendarGridBody: [0.30, 0.34]
    CalendarGridHead: [0.30, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Table · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-markdown-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table that can show content, and have room for content in a table. | Only this one can appear only sometimes, has a row group that can show content, and has a row group in a table. |
| [Table · docs](../rhodist-pilot-bits-ui/docs-docs-src-lib-components-ui-table-table-table.md) | docs | Svelte | 55.4 | Both are tables. Both have a table that can show content, and have room for content in a table. | Only this one can appear only sometimes, has a row group that can show content, and has a row group in a table. |
| [Table · naive-ui](../rhodist-pilot-naive-ui/naive-ui-table.md) | naive-ui | Vue | 71.1 | Both are tables. Both have a table that can show content, and have room for content in a table. | Only this one can appear only sometimes, has a row group that can show content, and has a row group in a table. |
| [NzTableInnerScroll](ng-zorro-antd-nztableinnerscroll.md) | ng-zorro-antd | Angular | 65.0 | Both can appear only sometimes, have a row group that can show content, and have a row group in a table and a table. | Only this one has a table that can show content, and has room for content in a table. Only NzTableInnerScroll can scroll. Not found in NzTableInnerScroll: what it is for. |
| [CdkTable](../angular-components/angular-cdk-cdktable.md) | @angular/cdk | Angular | 87.1 | Both can appear only sometimes, and have a row group that can show content. | Only this one has a table that can show content, and has room for content in a table and a row group in a table. Only CdkTable has a row group and room for content. Not found in CdkTable: what it is for. |
| [NzTfootSummary](ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both can appear only sometimes, and have a row group that can show content. | This one is a table and NzTfootSummary is a row group. Only this one has a table that can show content, and has room for content in a table and a row group in a table. Only NzTfootSummary has room for content in a row group. |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, and have a row group that can show content. | This one is a table and CalendarGridBody is a row group. Only this one has a table that can show content, and has room for content in a table and a row group in a table. Only CalendarGridBody has room for content in a row group and room for content. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, and have a row group that can show content. | This one is a table and CalendarGridHead is a row group. Only this one has a table that can show content, and has room for content in a table and a row group in a table. Only CalendarGridHead has room for content in a row group and room for content. |
