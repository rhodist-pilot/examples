---
name: NzPaginationSimple
repository: rhodist-pilot/ng-zorro-antd
source: components/pagination/pagination-simple.component.ts
framework: Angular
written or installed: written
owner: "@vthinkxie"
score: 71.62
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - input documentation
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - NzPagination
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzPaginationSimple

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzPaginationSimple
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPaginationSimple"]{0.6923, 1.0000, 0.8095, 0.0000, 0.5692, 0.5952, 0.9167, 1.0000, 0.5000, 1.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: itemRender, disabled, locale, total, pageIndex, pageSize, onPageIndexChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 41.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: disabled, total, pageIndex, pageSize. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzPaginationSimple"] --> u0["NzPagination"]
```

**Components built on NzPaginationSimple**

- [NzPagination](ng-zorro-antd-nzpagination.md)

## Similarity

```mermaid
quadrantChart
    title NzPaginationSimple
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzPaginationSimple: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPagination: [0.75, 0.40]
    NzTable: [0.57, 0.37]
    NzPaginationDefault: [0.41, 0.42]
    NzListItemActions: [0.33, 0.45]
    ListBody: [0.33, 0.57]
    NzTabNavOperation: [0.31, 0.55]
    ProgressTrackerVerticalView: [0.29, 0.51]
    NzPaginationItem: [0.29, 0.60]
```

The most similar is NzPagination. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPagination](ng-zorro-antd-nzpagination.md) | ng-zorro-antd | Angular | 65.6 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Not found in NzPagination: what it is for. |
| [NzTable](ng-zorro-antd-nztable.md) | ng-zorro-antd | Angular | 63.5 | Both have a list item that can be disabled, carry a label and be pressed, and have a text field that can respond to keys. | Only NzTable can scroll, has a row group that can show content, and has a row group in a table. Not found in NzTable: what it is for. |
| [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) | ng-zorro-antd | Angular | 67.0 | Both are lists. Both can appear only sometimes, have a list item that can be disabled and show content, and have a list item in a list. | Only this one has a list item that can carry a label and be pressed, and has a text field that can respond to keys. |
| [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) | ng-zorro-antd | Angular | 68.8 | Both are lists. Both can appear only sometimes, have a list item that can show content, and have text in a list item and a list item in a list. | Only this one has a list item that can be disabled, carry a label and be pressed. |
| [ListBody](../rhodist-pilot-ant-design/antd-listbody.md) | antd | React | 75.5 | Both are lists. Both can be disabled and be pressed, have a list item that can carry a label, and have text in a list item. | Only this one has a list item that can be disabled and be pressed, and has a text field that can respond to keys. Only ListBody has a list that can scroll, has text that can react to hover, and has a button that can carry a label. |
| [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) | ng-zorro-antd | Angular | 74.8 | Both are lists. Both can appear only sometimes, have a list item that can be pressed and show content, and have a list item in a list. | Only this one has a list item that can be disabled and carry a label, and has a text field that can respond to keys. Only NzTabNavOperation has a button that can be hidden, react to hover and take focus. |
| [ProgressTrackerVerticalView](../rhodist-pilot-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) | SparkComponentProgressTracker | SwiftUI | 72.0 | Both are lists. Both can be disabled and appear only sometimes, and have a list and text. | Only this one has a list item that can carry a label and be pressed, and has a text field that can respond to keys. |
| [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both can be disabled, and have a list item that can carry a label, be pressed and show content. | This one is a list and NzPaginationItem is a list item. Only this one has a list item that can be disabled, and has a text field that can respond to keys and be disabled. Only NzPaginationItem has a button that can carry a label and be disabled, and has a button in a list item. |
