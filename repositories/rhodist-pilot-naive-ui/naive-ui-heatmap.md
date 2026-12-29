---
name: Heatmap
repository: rhodist-pilot/naive-ui
source: src/heatmap/src/Heatmap.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 62.32
findings:
  - boolean input hygiene
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Heatmap

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Heatmap
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Heatmap"]{1.0000, 0.5945, 0.2143, 0.0000, 0.5000, 0.7355, 1.0000, 0.6000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: activeColors, colorTheme, data, loadingData, fillCalendarLeading, firstDayOfWeek, loading, minimumColor, showColorIndicator, showWeekLabels, showMonthLabels, size, tooltip, xGap, yGap. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 119.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 18.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 371.1 KB of code from outside its repository, mostly from lodash-es, date-fns, vueuc. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: activeColors, colorTheme, data, loadingData, firstDayOfWeek, size, tooltip, xGap, yGap. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showColorIndicator / showWeekLabels / showMonthLabels. Combine them into a single input that lists the options. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 442 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["HeatmapColorIndicator"] --> c["Heatmap"]
  p1["Rect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Heatmap
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Heatmap: [0.93, 0.50] radius: 8, color: #1a7f37
    NzDescriptions: [0.34, 0.65]
    CdkTextColumn: [0.23, 0.88]
    Table.Grid: [0.19, 0.56]
    TableRoot: [0.18, 0.55]
    TableBodyCellRenderer: [0.15, 0.51]
    NzTableFixedRow: [0.15, 0.63]
    CalendarHeadCell: [0.14, 0.46]
    TableBodyRowRenderer: [0.13, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzDescriptions](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdescriptions.md) | ng-zorro-antd | Angular | 71.3 | Both can span rows or columns, have a cell that can show content, have text that can show content, and have a cell in a row. | Only this one can appear elsewhere on the page, and has a column header that can span rows or columns and show content. Only NzDescriptions has a cell that can span rows or columns, and has text in a cell. Not found in this one: what it is for. |
| [CdkTextColumn](../angular-components/angular-cdk-cdktextcolumn.md) | @angular/cdk | Angular | 85.3 | Both have a cell that can show content, and have a column header that can show content. | Only this one can appear elsewhere on the page, has a column header that can span rows or columns, and has text that can show content. Only CdkTextColumn has a cell and a column header. Not found in this one: what it is for. |
| [Table.Grid](../rhodist-pilot-spark-web/spark-ui-components-table-grid.md) | @spark-ui/components | React | 65.8 | Both can span rows or columns, have a cell that can show content, have text that can show content, and have a cell in a row. | Only this one can appear elsewhere on the page, has a column header that can show content, and has room for content in a cell. Only Table.Grid has a row that can take focus and be pressed, and has a cell that can span rows or columns. Not found in either: what it is for. |
| [TableRoot](../rhodist-pilot-spark-web/spark-ui-components-tableroot.md) | @spark-ui/components | React | 65.5 | Both can span rows or columns, have a cell that can show content, have text that can show content, and have a cell in a row. | Only this one can appear elsewhere on the page, has a column header that can show content, and has room for content in a cell. Only TableRoot has a row that can take focus and be pressed, and has a cell that can span rows or columns. Not found in this one: what it is for. |
| [TableBodyCellRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodycellrenderer.md) | @spark-ui/components | React | 63.1 | Both can appear only sometimes, have a cell that can show content, and have text that can show content. | Only this one can appear elsewhere on the page, and has a column header that can span rows or columns and show content. Only TableBodyCellRenderer has a cell that can respond to keys, and has text in a cell. Not found in this one: what it is for. |
| [NzTableFixedRow](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztablefixedrow.md) | ng-zorro-antd | Angular | 70.0 | Both can appear only sometimes, have a cell that can show content, and have room for content in a cell. | Only this one can appear elsewhere on the page, and has a column header that can span rows or columns and show content. Only NzTableFixedRow has a cell. Not found in this one: what it is for. |
| [CalendarHeadCell](../rhodist-pilot-bits-ui/bits-ui-calendarheadcell.md) | bits-ui | Svelte | 60.2 | Both can appear only sometimes, have a column header that can show content, and have room for content. | Only this one can appear elsewhere on the page, has a column header that can span rows or columns, and has a cell that can show content. Only CalendarHeadCell has room for content in a column header and a column header. Not found in this one: what it is for. |
| [TableBodyRowRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodyrowrenderer.md) | @spark-ui/components | React | 52.3 | Both have a cell that can show content, have text that can show content, and have a cell in a row and a row. | Only this one can appear elsewhere on the page, and has a column header that can span rows or columns and show content. Only TableBodyRowRenderer has a row that can take focus and be pressed, and has a cell that can respond to keys. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
