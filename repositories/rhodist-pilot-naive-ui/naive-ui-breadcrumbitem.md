---
name: BreadcrumbItem
repository: rhodist-pilot/naive-ui
source: src/breadcrumb/src/BreadcrumbItem.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 76.12
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BreadcrumbItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BreadcrumbItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BreadcrumbItem"]{1.0000, 1.0000, 0.9429, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: separator, href, clickable, showSeparator, onClick. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: onClick. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title BreadcrumbItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BreadcrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WaStep: [0.42, 0.56]
    WaTimelineItem: [0.41, 0.53]
    ProgressTracker.Step: [0.37, 0.63]
    Pagination.Item: [0.33, 0.64]
    Pagination.FirstPageTrigger: [0.32, 0.61]
    Pagination.LastPageTrigger: [0.32, 0.61]
    Pagination.NextTrigger: [0.32, 0.61]
    Pagination.PrevTrigger: [0.32, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaStep](../rhodist-pilot-webawesome/awesome-me-webawesome-wastep.md) | @awesome.me/webawesome | Lit | 79.6 | Both are list items. Both can mark the current item, have text that can be hidden and show content, and have a list item. | Only this one can go somewhere and be pressed. Only WaStep has a list item that can show that it is busy, has a button that can be disabled, and has text in a button. |
| [WaTimelineItem](../rhodist-pilot-webawesome/awesome-me-webawesome-watimelineitem.md) | @awesome.me/webawesome | Lit | 78.2 | Both are list items. Both have text that can be hidden and show content, and have a list item. | Only this one can mark the current item, go somewhere and be pressed. Only WaTimelineItem has room for content in text. |
| [ProgressTracker.Step](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both are list items. Both can mark the current item, be pressed and appear only sometimes, and have a list item. | Only this one can go somewhere, and has text that can be hidden and show content. Only ProgressTracker.Step has a button that can carry a label and be disabled, and has room for content in a button. |
| [Pagination.Item](../rhodist-pilot-spark-web/spark-ui-components-pagination-item.md) | @spark-ui/components | React | 84.2 | Both are list items. Both can go somewhere, be hidden and be pressed, and have text that can show content. | Only this one can mark the current item, and has text that can be hidden. Only Pagination.Item has a button that can announce changes, show that it is busy and be disabled. |
| [Pagination.FirstPageTrigger](../rhodist-pilot-spark-web/spark-ui-components-pagination-firstpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both can go somewhere, be hidden and be pressed, and have text that can show content. | Only this one can mark the current item, and has text that can be hidden. Only Pagination.FirstPageTrigger has a button that can announce changes, show that it is busy and be disabled. |
| [Pagination.LastPageTrigger](../rhodist-pilot-spark-web/spark-ui-components-pagination-lastpagetrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both can go somewhere, be hidden and be pressed, and have text that can show content. | Only this one can mark the current item, and has text that can be hidden. Only Pagination.LastPageTrigger has a button that can announce changes, show that it is busy and be disabled. |
| [Pagination.NextTrigger](../rhodist-pilot-spark-web/spark-ui-components-pagination-nexttrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both can go somewhere, be hidden and be pressed, and have text that can show content. | Only this one can mark the current item, and has text that can be hidden. Only Pagination.NextTrigger has a button that can announce changes, show that it is busy and be disabled. |
| [Pagination.PrevTrigger](../rhodist-pilot-spark-web/spark-ui-components-pagination-prevtrigger.md) | @spark-ui/components | React | 82.9 | Both are list items. Both can go somewhere, be hidden and be pressed, and have text that can show content. | Only this one can mark the current item, and has text that can be hidden. Only Pagination.PrevTrigger has a button that can announce changes, show that it is busy and be disabled. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
