---
name: NzTfootSummary
repository: rhodist-pilot/ng-zorro-antd
source: components/table/src/table/tfoot-summary.component.ts
framework: Angular
written or installed: written
owner: none
score: 76.04
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - CalendarGridBody
  - CalendarGridHead
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzTfootSummary

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTfootSummary
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTfootSummary"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzFixed. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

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
    title NzTfootSummary
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTfootSummary: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarGridBody: [0.79, 0.24]
    CalendarGridHead: [0.79, 0.24]
    TableBody: [0.72, 0.16]
    TableFooter: [0.72, 0.16]
    TableHeader: [0.72, 0.16]
    Tbody: [0.72, 0.44]
    Thead: [0.72, 0.44]
    CdkTable: [0.59, 0.68]
```

The most similar is CalendarGridBody. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both can appear only sometimes, have a row group that can show content, and have room for content in a row group. | Only CalendarGridBody has room for content. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both can appear only sometimes, have a row group that can show content, and have room for content in a row group. | Only CalendarGridHead has room for content. |
| [TableBody](../rhodist-pilot-bits-ui/docs-tablebody.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only this one can appear only sometimes. |
| [TableFooter](../rhodist-pilot-bits-ui/docs-tablefooter.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only this one can appear only sometimes. |
| [TableHeader](../rhodist-pilot-bits-ui/docs-tableheader.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only this one can appear only sometimes. |
| [Tbody](../rhodist-pilot-naive-ui/naive-ui-tbody.md) | naive-ui | Vue | 72.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only this one can appear only sometimes. |
| [Thead](../rhodist-pilot-naive-ui/naive-ui-thead.md) | naive-ui | Vue | 72.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only this one can appear only sometimes. |
| [CdkTable](../angular-components/angular-cdk-cdktable.md) | @angular/cdk | Angular | 87.1 | Both can appear only sometimes, and have a row group that can show content. | Only this one has room for content in a row group. Only CdkTable has room for content. Not found in CdkTable: what it is for. |
