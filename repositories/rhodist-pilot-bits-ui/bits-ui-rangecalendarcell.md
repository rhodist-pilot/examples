---
name: RangeCalendarCell
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/range-calendar/components/range-calendar-cell.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.1
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - CalendarCell
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RangeCalendarCell

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RangeCalendarCell
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RangeCalendarCell"]{1.0000, 1.0000, 0.7083, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title RangeCalendarCell
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RangeCalendarCell: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarCell: [0.89, 0.50]
    InputChip: [0.31, 0.72]
    ChipSelectable: [0.28, 0.85]
    ConfiguredChip: [0.28, 0.55]
    DateTable: [0.26, 0.47]
    DecadeTable: [0.26, 0.51]
    MonthTable: [0.26, 0.50]
    QuarterTable: [0.26, 0.50]
```

The most similar is CalendarCell. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarCell](bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both are grid cells. Both have a grid cell that can show content, be disabled and be selected, and have room for content in a grid cell. | — |
| [InputChip](../compose-material3/material3-inputchip.md) | material3 | Jetpack Compose | 82.4 | Both can be selected, be disabled and show content, and have room for content. | Only this one can appear only sometimes. Only InputChip can be pressed. Not found in InputChip: what it is for. |
| [ChipSelectable](../rhodist-pilot-spark-android/spark-chipselectable.md) | spark | Jetpack Compose | 89.9 | Both can be selected, be disabled, appear only sometimes and show content. | Only ChipSelectable can be pressed. Not found in ChipSelectable: what it is for. |
| [ConfiguredChip](../rhodist-pilot-spark-android/spark-catalog-configuredchip.md) | spark-catalog | Jetpack Compose | 72.3 | Both can be selected, be disabled, appear only sometimes and show content. | Only ConfiguredChip can be pressed. Not found in ConfiguredChip: what it is for. |
| [DateTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-datetable.md) | ng-zorro-antd | Angular | 67.2 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid cell and DateTable is a grid. Only this one has room for content in a grid cell and room for content. Only DateTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [DecadeTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-decadetable.md) | ng-zorro-antd | Angular | 69.5 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid cell and DecadeTable is a grid. Only this one has room for content in a grid cell and room for content. Only DecadeTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [MonthTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-monthtable.md) | ng-zorro-antd | Angular | 69.2 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid cell and MonthTable is a grid. Only this one has room for content in a grid cell and room for content. Only MonthTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [QuarterTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-quartertable.md) | ng-zorro-antd | Angular | 69.2 | Both have a grid cell that can show content, be disabled and be selected. | This one is a grid cell and QuarterTable is a grid. Only this one has room for content in a grid cell and room for content. Only QuarterTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
