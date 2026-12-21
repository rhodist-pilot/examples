---
name: CalendarHeadCell
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/calendar/components/calendar-head-cell.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 60.21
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

# CalendarHeadCell

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarHeadCell
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CalendarHeadCell"]{1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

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
    title CalendarHeadCell
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarHeadCell: [0.93, 0.50] radius: 8, color: #1a7f37
    TableHead: [0.71, 0.42]
    Th · docs: [0.71, 0.42]
    Th · naive-ui: [0.71, 0.70]
    CdkTextColumn: [0.46, 0.92]
    NzThSelection: [0.30, 0.51]
    NzThAddOn: [0.27, 0.51]
    ColorInput: [0.20, 0.59]
    TableColumnHeader: [0.20, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableHead](docs-tablehead.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only this one can appear only sometimes, and has room for content. |
| [Th · docs](docs-th.md) | docs | Svelte | 55.4 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only this one can appear only sometimes, and has room for content. |
| [Th · naive-ui](../rhodist-pilot-naive-ui/naive-ui-th.md) | naive-ui | Vue | 72.4 | Both are column headers. Both have a column header that can show content, and have room for content in a column header. | Only this one can appear only sometimes, and has room for content. |
| [CdkTextColumn](../angular-components/angular-cdk-cdktextcolumn.md) | @angular/cdk | Angular | 85.3 | Both are column headers. Both have a column header that can show content. | Only this one can appear only sometimes, and has room for content in a column header and room for content. Only CdkTextColumn has a cell that can show content. |
| [NzThSelection](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzthselection.md) | ng-zorro-antd | Angular | 60.9 | Both are column headers. Both can appear only sometimes, have a column header that can show content, and have room for content in a column header. | Only this one has room for content. Only NzThSelection has text that can change a value and hold a value, and has a list item that can be pressed. |
| [NzThAddOn](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzthaddon.md) | ng-zorro-antd | Angular | 61.0 | Both are column headers. Both can appear only sometimes, have a column header that can show content, and have room for content in a column header. | Only this one has room for content. Only NzThAddOn has a column header that can be pressed, and has text that can change a value and hold a value. |
| [ColorInput](../rhodist-pilot-ant-design/antd-colorinput.md) | antd | React | 65.9 | Both can appear only sometimes and show content, and have room for content. | Only this one has room for content in a column header. Not found in ColorInput: what it is for. |
| [TableColumnHeader](../rhodist-pilot-spark-web/spark-ui-components-tablecolumnheader.md) | @spark-ui/components | React | 65.1 | Both are column headers. Both can appear only sometimes and show content, and have a column header. | Only this one has a column header that can show content, and has room for content in a column header and room for content. Only TableColumnHeader has a column header that can respond to keys, has a button that can respond to keys, and has a text field that can be disabled. |
