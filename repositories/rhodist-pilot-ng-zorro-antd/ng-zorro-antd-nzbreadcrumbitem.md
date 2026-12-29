---
name: NzBreadCrumbItem
repository: rhodist-pilot/ng-zorro-antd
source: components/breadcrumb/breadcrumb-item.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 72.38
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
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

# NzBreadCrumbItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzBreadCrumbItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzBreadCrumbItem"]{1.0000, 0.8000, 0.2857, 0.4000, 0.5952, 0.9167, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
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
- **Bundle size.** The component's code is 126.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 18.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-breadcrumb-separator"] --> c["NzBreadCrumbItem"]
  c --> u0["NzBreadCrumb"]
```

**Components built on NzBreadCrumbItem**

- [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md)

## Similarity

```mermaid
quadrantChart
    title NzBreadCrumbItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzBreadCrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Text: [0.58, 0.49]
    Checkbox: [0.55, 0.65]
    Code: [0.55, 0.43]
    Dropdown.Value: [0.55, 0.62]
    NzFormLabel: [0.55, 0.39]
    TableHeaderSelectionCheckbox: [0.55, 0.37]
    TableSelectionCheckbox: [0.55, 0.41]
    AvatarFallback: [0.54, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Text](../rhodist-pilot-naive-ui/naive-ui-text.md) | naive-ui | Vue | 71.7 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in this one: what it is for. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has room for content. Not found in this one: what it is for. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has room for content. Not found in this one: what it is for. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has room for content. Not found in this one: what it is for. |
| [NzFormLabel](ng-zorro-antd-nzformlabel.md) | ng-zorro-antd | Angular | 65.6 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has room for content. Not found in either: what it is for. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has room for content. Not found in this one: what it is for. |
| [TableSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has room for content. Not found in this one: what it is for. |
| [AvatarFallback](../rhodist-pilot-bits-ui/bits-ui-avatarfallback.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have text that can show content, and have room for content in text. | Not found in either: what it is for. |
