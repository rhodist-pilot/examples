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
rhodist version: source-28849daf2d67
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

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzFor, nzRequired, nzNoColon, nzTooltipTitle, nzTooltipIcon, nzLabelAlign, nzLabelWrap. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 148718 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23238 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: nzRequired. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 8 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
