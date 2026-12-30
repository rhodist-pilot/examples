---
name: LinkPreviewTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/link-preview/components/link-preview-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 65.6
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

# LinkPreviewTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LinkPreviewTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["LinkPreviewTrigger"]{1.0000, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: ref, id, child, children. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: ref, id, child, children. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 158.1 KB of code from outside its repository, mostly from runed, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 39.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayer.Anchor"] --> c["LinkPreviewTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title LinkPreviewTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LinkPreviewTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePickerTrigger: [0.55, 0.45]
    DateRangePickerTrigger: [0.55, 0.45]
    PopoverTrigger · bits-ui: [0.55, 0.62]
    PopoverTrigger · radix-ui/react-popover: [0.49, 0.68]
    AlertDialogTrigger: [0.47, 0.63]
    DialogTrigger · radix-ui/react-dialog: [0.47, 0.67]
    DialogTrigger · bits-ui: [0.47, 0.52]
    MenuTrigger: [0.47, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DatePickerTrigger](bits-ui-datepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, react to hover, control another part and open and close. | Only this one has a button that can react to focus. Only DatePickerTrigger has a button that can respond to keys and be disabled. Not found in either: what it is for. |
| [DateRangePickerTrigger](bits-ui-daterangepickertrigger.md) | bits-ui | Svelte | 62.8 | Both have a button that can open a popup, react to hover, control another part and open and close. | Only this one has a button that can react to focus. Only DateRangePickerTrigger has a button that can respond to keys and be disabled. Not found in either: what it is for. |
| [PopoverTrigger · bits-ui](bits-ui-popovertrigger.md) | bits-ui | Svelte | 73.0 | Both have a button that can open a popup, react to hover, control another part and open and close. | Only this one has a button that can react to focus. Only PopoverTrigger · bits-ui has a button that can respond to keys and be disabled. Not found in either: what it is for. |
| [PopoverTrigger · @radix-ui/react-popover](../rhodist-pilot-primitives/radix-ui-react-popover-popovertrigger.md) | @radix-ui/react-popover | React | 76.2 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can react to hover and react to focus, and has room for content in a button. Not found in this one: what it is for. |
| [AlertDialogTrigger](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | @radix-ui/react-alert-dialog | React | 73.3 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can react to hover and react to focus. Not found in this one: what it is for. |
| [DialogTrigger · @radix-ui/react-dialog](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogtrigger.md) | @radix-ui/react-dialog | React | 75.9 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one can appear only sometimes, and has a button that can react to hover and react to focus. Not found in this one: what it is for. |
| [DialogTrigger · bits-ui](bits-ui-dialogtrigger.md) | bits-ui | Svelte | 66.6 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can react to hover and react to focus. Only DialogTrigger · bits-ui has a button that can respond to keys and be disabled. Not found in this one: what it is for. |
| [MenuTrigger](bits-ui-menutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can open a popup, control another part, open and close and show content. | Only this one has a button that can react to hover and react to focus. Only MenuTrigger has a button that can respond to keys and be disabled. Not found in either: what it is for. |
