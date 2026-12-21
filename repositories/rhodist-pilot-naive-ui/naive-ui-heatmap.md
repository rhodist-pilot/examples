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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: activeColors, colorTheme, data, loadingData, fillCalendarLeading, firstDayOfWeek, loading, minimumColor, showColorIndicator, showWeekLabels, showMonthLabels, size, tooltip, xGap, yGap. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 119504 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 18315 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 371.1 KB of code from outside its repository, most of it from lodash-es, date-fns, vueuc. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: activeColors, colorTheme, data, loadingData, firstDayOfWeek, size, tooltip, xGap, yGap. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showColorIndicator / showWeekLabels / showMonthLabels. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 28. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 442 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
