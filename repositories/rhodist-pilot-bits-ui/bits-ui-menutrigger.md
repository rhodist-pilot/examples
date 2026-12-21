---
name: MenuTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/menu/components/menu-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 71.31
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
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MenuTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuTrigger"]{1.0000, 1.0000, 0.7500, 0.1191, 0.0000, 0.7857, 0.9167, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children, type. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayerAnchor"] --> c["MenuTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title MenuTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogTrigger: [0.74, 0.42]
    DropdownMenuTrigger: [0.67, 0.63]
    DatePickerTrigger: [0.65, 0.36]
    DateRangePickerTrigger: [0.65, 0.36]
    PopoverTrigger · bits-ui: [0.65, 0.53]
    CollapsibleTrigger: [0.62, 0.42]
    PopoverTrigger · radix-ui/react-popover: [0.51, 0.56]
    AlertDialogTrigger: [0.50, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogTrigger](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Not found in this one: what it is for. |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 78.9 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has room for content in a button and room for content. Not found in this one: what it is for. |
| [DatePickerTrigger](bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only DatePickerTrigger has a button that can react to hover. Not found in either: what it is for. |
| [DateRangePickerTrigger](bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only DateRangePickerTrigger has a button that can react to hover. Not found in either: what it is for. |
| [PopoverTrigger · bits-ui](bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only PopoverTrigger · bits-ui has a button that can react to hover. Not found in either: what it is for. |
| [CollapsibleTrigger](bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can open a popup. Not found in this one: what it is for. |
| [PopoverTrigger · @radix-ui/react-popover](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 74.9 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can respond to keys and be disabled, and has room for content in a button. Not found in this one: what it is for. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can respond to keys and be disabled. Not found in this one: what it is for. |
