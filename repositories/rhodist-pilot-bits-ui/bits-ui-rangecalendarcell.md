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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: children, child, id, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
