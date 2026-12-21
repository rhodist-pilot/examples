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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, ref, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: children, child, ref, id. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CalendarGrid
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarGrid: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxChip: [0.25, 0.78]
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
| [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md) | @base-ui/react | React | 81.5 | Both can be read-only, be disabled, take focus and show content. | Only this one can appear only sometimes, and has room for content in a grid. Only ComboboxChip can respond to keys. Not found in ComboboxChip: what it is for. |
| [DateTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-datetable.md) | ng-zorro-antd | Angular | 67.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only DateTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [DecadeTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-decadetable.md) | ng-zorro-antd | Angular | 69.5 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only DecadeTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [MonthTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-monthtable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only MonthTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [QuarterTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-quartertable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only QuarterTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [YearTable](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-yeartable.md) | ng-zorro-antd | Angular | 69.2 | Both are grids. Both can be disabled, appear only sometimes and show content, and have a grid. | Only this one has a grid that can show content, be disabled and take focus. Only YearTable has a grid cell that can react to hover and carry a label, and has a column header that can carry a label. |
| [ContextMenuTrigger](bits-ui-contextmenutrigger.md) | bits-ui | Svelte | 66.1 | Both can take focus, appear only sometimes and show content, and have room for content. | Only this one has a grid that can be disabled and be read-only. Not found in ContextMenuTrigger: what it is for. |
| [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) | @base-ui/react | React | 75.3 | Both can be read-only, take focus, appear only sometimes and show content. | Only this one has a grid that can be disabled, and has room for content in a grid. Only ComboboxList can take several choices and respond to keys. Not found in ComboboxList: what it is for. |
