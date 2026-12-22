---
name: DateRangePickerTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/date-range-picker/components/date-range-picker-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 62.83
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - input naming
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

# DateRangePickerTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DateRangePickerTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DateRangePickerTrigger"]{1.0000, 0.4167, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, onkeydown. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: ref, onkeydown. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: onkeydown (event). _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 83.2 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["PopoverTrigger"] --> c["DateRangePickerTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title DateRangePickerTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DateRangePickerTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePickerTrigger: [0.74, 0.50]
    PopoverTrigger: [0.74, 0.67]
    DialogTrigger: [0.65, 0.56]
    MenuTrigger: [0.65, 0.64]
    DropdownMenuTrigger: [0.58, 0.78]
    LinkPreviewTrigger: [0.55, 0.55]
    CollapsibleTrigger: [0.55, 0.56]
    NavigationMenuTrigger: [0.49, 0.64]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DatePickerTrigger](bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, react to hover, control another part and open and close. | Not found in either: what it is for. |
| [PopoverTrigger](bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both have a button that can open a popup, react to hover, control another part and open and close. | Not found in either: what it is for. |
| [DialogTrigger](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can react to hover. Not found in this one: what it is for. |
| [MenuTrigger](bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can react to hover. Not found in either: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has a button that can react to hover, and has room for content in a button and room for content. Not found in this one: what it is for. |
| [LinkPreviewTrigger](bits-ui-linkpreviewtrigger.md) | bits-ui | Svelte | 65.6 | Both have a button that can open a popup, react to hover, control another part and open and close. | Only this one has a button that can respond to keys and be disabled. Only LinkPreviewTrigger has a button that can react to focus. Not found in either: what it is for. |
| [CollapsibleTrigger](bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can open a popup and react to hover. Not found in this one: what it is for. |
| [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can react to hover, control another part, open and close and respond to keys. | Only this one has a button that can open a popup. Only NavigationMenuTrigger has text that can control another part and show content, and has a button that can take focus. Not found in this one: what it is for. |
