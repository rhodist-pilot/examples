---
name: CalendarGridRow
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/calendar/components/calendar-grid-row.svelte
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
rhodist version: source-28849daf2d67
---

# CalendarGridRow

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarGridRow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CalendarGridRow"]{1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
    title CalendarGridRow
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarGridRow: [0.93, 0.50] radius: 8, color: #1a7f37
    TableRow: [0.72, 0.42]
    Tr · docs: [0.72, 0.42]
    Tr · naive-ui: [0.72, 0.70]
    CdkFooterRow: [0.67, 0.77]
    CdkHeaderRow: [0.67, 0.77]
    CdkRow: [0.67, 0.77]
    ComboboxRow: [0.67, 0.91]
    Descriptions: [0.52, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableRow](docs-tablerow.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content, and have room for content in a row. | Only this one can appear only sometimes, and has room for content. |
| [Tr · docs](docs-tr.md) | docs | Svelte | 55.4 | Both are rows. Both have a row that can show content, and have room for content in a row. | Only this one can appear only sometimes, and has room for content. |
| [Tr · naive-ui](../rhodist-pilot-naive-ui/naive-ui-tr.md) | naive-ui | Vue | 72.4 | Both are rows. Both have a row that can show content, and have room for content in a row. | Only this one can appear only sometimes, and has room for content. |
| [CdkFooterRow](../angular-components/angular-cdk-cdkfooterrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | Only this one can appear only sometimes, and has room for content in a row and room for content. |
| [CdkHeaderRow](../angular-components/angular-cdk-cdkheaderrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | Only this one can appear only sometimes, and has room for content in a row and room for content. |
| [CdkRow](../angular-components/angular-cdk-cdkrow.md) | @angular/cdk | Angular | 76.2 | Both are rows. Both have a row that can show content. | Only this one can appear only sometimes, and has room for content in a row and room for content. |
| [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md) | @base-ui/react | React | 85.0 | Both are rows. Both have a row that can show content. | Only this one can appear only sometimes, and has room for content in a row and room for content. |
| [Descriptions](../rhodist-pilot-naive-ui/naive-ui-descriptions.md) | naive-ui | Vue | 66.3 | Both can appear only sometimes, and have a row that can show content. | This one is a row and Descriptions is a table. Only this one has room for content in a row and room for content. Only Descriptions has a cell in a row, a row group in a table and a row in a row group. |
