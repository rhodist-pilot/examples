---
name: Th
repository: rhodist-pilot/naive-ui
source: src/table/src/Th.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.44
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - TableHead
  - Th · docs
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Th

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Th
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Th"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Th
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Th · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    TableHead: [0.79, 0.22]
    Th · docs: [0.79, 0.22]
    CalendarHeadCell: [0.71, 0.30]
    CdkTextColumn: [0.49, 0.72]
    NzThSelection: [0.29, 0.31]
    NzThAddOn: [0.26, 0.31]
    TableColumnHeader: [0.19, 0.38]
    Heatmap: [0.12, 0.33]
```

The most similar is TableHead. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableHead](../rhodist-pilot-bits-ui/docs-tablehead.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | — |
| [Th · docs](../rhodist-pilot-bits-ui/docs-th.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | — |
| [CalendarHeadCell](../rhodist-pilot-bits-ui/bits-ui-calendarheadcell.md) | bits-ui | Svelte | 60.2 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only CalendarHeadCell can appear only sometimes, and has room for content. |
| [CdkTextColumn](../angular-components/angular-cdk-cdktextcolumn.md) | @angular/cdk | Angular | 85.3 | Both are column headers. Both have a column header that can show content. | Only this one has room for content in a column header. Only CdkTextColumn has a cell that can show content. |
| [NzThSelection](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only NzThSelection has text that can change a value and hold a value, and has a list item that can be pressed. |
| [NzThAddOn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only NzThAddOn has a column header that can be pressed, and has text that can change a value and hold a value. |
| [TableColumnHeader](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnheader.md) | @spark-ui/components | React | 65.1 | Both are column headers. Both can show content, and have a column header. | Only this one has a column header that can show content, and has room for content in a column header. Only TableColumnHeader has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. |
| [Heatmap](naive-ui-heatmap.md) | naive-ui | Vue | 62.3 | Both have a column header that can show content. | Only this one has room for content in a column header and a column header. Only Heatmap can appear elsewhere on the page, has a column header that can span rows or columns, and has a cell that can show content. Not found in Heatmap: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
