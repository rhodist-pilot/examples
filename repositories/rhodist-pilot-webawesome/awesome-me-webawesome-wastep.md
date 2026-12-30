---
name: WaStep
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/step/step.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 79.56
findings:
  - changelog
  - edge case coverage
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - no known vulnerabilities
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaStep

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaStep
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaStep"]{1.0000, 1.0000, 0.9259, 0.4683, 0.6000, 0.1667, 0.9167, 0.5000, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 153.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 31.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: role. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: name, role. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaStep
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaStep: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTracker.Step: [0.43, 0.57]
    BreadcrumbItem: [0.42, 0.44]
    WaTimelineItem: [0.36, 0.48]
    ListItem: [0.36, 0.54]
    FileUpload.RejectedFile: [0.36, 0.51]
    Pagination.Item: [0.32, 0.58]
    NzPaginationItem: [0.32, 0.47]
    Pagination.FirstPageTrigger: [0.32, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressTracker.Step](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both are list items. Both have a list item that can mark the current item, have a button that can be disabled, and have a button in a list item. | Only this one has a list item that can show that it is busy, has a button that can mark the current item, and has text that can be hidden. Only ProgressTracker.Step has a button that can carry a label and be pressed, and has room for content in a button. |
| [BreadcrumbItem](../rhodist-pilot-naive-ui/naive-ui-breadcrumbitem.md) | naive-ui | Vue | 76.1 | Both are list items. Both can mark the current item, have text that can be hidden and show content, and have a list item. | Only this one has a list item that can show that it is busy, has a button that can be disabled, and has text in a button. Only BreadcrumbItem can go somewhere and be pressed. |
| [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) | @awesome.me/webawesome | Lit | 78.2 | Both are list items. Both have text that can be hidden and show content, and have a list item and text in a list item. | Only this one has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both are list items. Both have a button that can be disabled, have text that can show content, and have a button in a list item and a list item. | Only this one has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. Only ListItem has a list item that can carry a label, has text that can react to hover, and has a button that can carry a label. |
| [FileUpload.RejectedFile](../rhodist-pilot-spark-web/spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both can show that it is busy and be hidden, have a button that can be disabled, and have text that can show content. | Only this one has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. Only FileUpload.RejectedFile has a button that can announce changes, show that it is busy and show content. |
| [Pagination.Item](../rhodist-pilot-spark-web/spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both are list items. Both can show that it is busy and be hidden, have a button that can be disabled, and have text that can show content. | Only this one has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. Only Pagination.Item has a button that can announce changes and show that it is busy, and has a link that can show content. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both have a button that can be disabled, and have a button in a list item, a list item and text in a list item. | Only this one has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. Only NzPaginationItem has a list item that can carry a label, be pressed and show content. |
| [Pagination.FirstPageTrigger](../rhodist-pilot-spark-web/spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both can show that it is busy and be hidden, have a button that can be disabled, and have text that can show content. | Only this one has a list item that can show that it is busy and mark the current item, and has a button that can mark the current item. Only Pagination.FirstPageTrigger has a button that can announce changes and show that it is busy, and has a link that can show content. |
