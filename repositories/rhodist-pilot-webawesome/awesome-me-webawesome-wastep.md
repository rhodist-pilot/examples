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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 153477 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31474 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: role. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: name, role. _Effort: medium._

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
