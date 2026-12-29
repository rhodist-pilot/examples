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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: listOfMeasureColumn, onListOfAutoWidth. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
