---
name: NzFormLabel
repository: rhodist-pilot/ng-zorro-antd
source: components/form/form-label.component.ts
framework: Angular
written or installed: written
owner: "@danranVm"
score: 65.57
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzFormLabel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzFormLabel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzFormLabel"]{1.0000, 0.8095, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 0.0000, 0.0715, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzFor, nzRequired, nzNoColon, nzTooltipTitle, nzTooltipIcon, nzLabelAlign, nzLabelWrap. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 148.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 23.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzRequired. Add a type to each one. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzFormLabel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzFormLabel: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.57, 0.76]
    Code: [0.57, 0.54]
    Dropdown.Value: [0.57, 0.73]
    TableHeaderSelectionCheckbox: [0.57, 0.48]
    TableSelectionCheckbox: [0.57, 0.53]
    NzBreadCrumbItem: [0.55, 0.61]
    Text: [0.55, 0.60]
    CardTimer: [0.54, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [TableSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [NzBreadCrumbItem](ng-zorro-antd-nzbreadcrumbitem.md) | ng-zorro-antd | Angular | 72.4 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only NzBreadCrumbItem has room for content. Not found in either: what it is for. |
| [Text](../rhodist-pilot-naive-ui/naive-ui-text.md) | naive-ui | Vue | 71.7 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only Text has room for content. Not found in this one: what it is for. |
| [CardTimer](../rhodist-pilot-bits-ui/docs-cardtimer.md) | docs | Svelte | 50.7 | Both can appear only sometimes, and have text that can show content. | Only this one has room for content in text. Not found in either: what it is for. |
