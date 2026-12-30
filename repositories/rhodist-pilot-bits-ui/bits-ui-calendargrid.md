---
name: CalendarGrid
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/calendar/components/calendar-grid.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.49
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
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CalendarGrid

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarGrid
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CalendarGrid"]{1.0000, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: children, child, ref, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: children, child, ref, id. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CalendarGrid
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarGrid: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxChip: [0.25, 0.80]
    DateTable: [0.21, 0.54]
    DecadeTable: [0.21, 0.58]
    MonthTable: [0.21, 0.58]
    QuarterTable: [0.21, 0.58]
    YearTable: [0.21, 0.58]
    ContextMenuTrigger: [0.14, 0.53]
    ComboboxList: [0.13, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md) | @base-ui/react | React | 82.5 | Both can be read-only, be disabled, take focus and show content. | Only this one can appear only sometimes, and has room for content in a grid. Only ComboboxChip can respond to keys. Not found in ComboboxChip: what it is for. |
| [DateTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-datetable.md) | ng-zorro-antd | Angular | 67.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only DateTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [DecadeTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-decadetable.md) | ng-zorro-antd | Angular | 69.5 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only DecadeTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [MonthTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-monthtable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only MonthTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [QuarterTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-quartertable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only QuarterTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [YearTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-yeartable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only YearTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [ContextMenuTrigger](bits-ui-contextmenutrigger.md) | bits-ui | Svelte | 66.1 | Both can take focus, appear only sometimes and show content, and have room for content. | Only this one has a grid that can be disabled and be read-only. Not found in ContextMenuTrigger: what it is for. |
| [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) | @base-ui/react | React | 75.3 | Both can be read-only, take focus, appear only sometimes and show content. | Only this one has a grid that can be disabled, and has room for content in a grid. Only ComboboxList can take several choices and respond to keys. Not found in ComboboxList: what it is for. |
