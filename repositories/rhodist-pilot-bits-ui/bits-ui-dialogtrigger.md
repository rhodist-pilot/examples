---
name: DialogTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/dialog/components/dialog-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.64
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
very similar components:
  - CollapsibleTrigger
  - DropdownMenuTrigger
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DialogTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DialogTrigger"]{1.0000, 1.0000, 0.4000, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref, children, child, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: id, ref, children, child, disabled. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title DialogTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenuTrigger: [0.82, 0.72]
    CollapsibleTrigger: [0.77, 0.50]
    MenuTrigger: [0.74, 0.58]
    PopoverTrigger · radix-ui/react-popover: [0.66, 0.66]
    DatePickerTrigger: [0.65, 0.44]
    DateRangePickerTrigger: [0.65, 0.44]
    PopoverTrigger · bits-ui: [0.65, 0.61]
    AlertDialogTrigger: [0.65, 0.61]
```

The most similar is DropdownMenuTrigger. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-dropdown-menu-dropdownmenutrigger.md) | @radix-ui/react-dropdown-menu | React | 79.7 | Both are buttons. Both have a button that can open a popup, control another part, open and close and respond to keys. | Only this one has room for content in a button and room for content. |
| [CollapsibleTrigger](bits-ui-collapsibletrigger.md) | bits-ui | Svelte | 66.6 | Both are buttons. Both have a button that can control another part, open and close, respond to keys and be disabled. | Only this one has a button that can open a popup. |
| [MenuTrigger](bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Not found in MenuTrigger: what it is for. |
| [PopoverTrigger · @radix-ui/react-popover](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can respond to keys and be disabled, and has room for content in a button. |
| [DatePickerTrigger](bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only DatePickerTrigger has a button that can react to hover. Not found in DatePickerTrigger: what it is for. |
| [DateRangePickerTrigger](bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only DateRangePickerTrigger has a button that can react to hover. Not found in DateRangePickerTrigger: what it is for. |
| [PopoverTrigger · bits-ui](bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both have a button that can open a popup, control another part, open and close and respond to keys. | Only PopoverTrigger · bits-ui has a button that can react to hover. Not found in PopoverTrigger · bits-ui: what it is for. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both are buttons. Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can respond to keys and be disabled. |
