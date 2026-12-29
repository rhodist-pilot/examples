---
name: TimeFieldInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/time-field/components/time-field-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.76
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
  - DateFieldInput
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TimeFieldInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimeFieldInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TimeFieldInput"]{1.0000, 1.0000, 0.7333, 0.1286, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref, children, child. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 83.6 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["DateFieldHiddenInput"] --> c["TimeFieldInput"]
```

## Similarity

```mermaid
quadrantChart
    title TimeFieldInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimeFieldInput: [0.93, 0.50] radius: 8, color: #1a7f37
    DateFieldInput: [0.91, 0.50]
    DateRangeFieldInput: [0.62, 0.51]
    TimeRangeFieldInput: [0.62, 0.51]
    CheckboxInput: [0.48, 0.40]
    DateFieldHiddenInput: [0.48, 0.40]
    HiddenInput: [0.48, 0.46]
    RadioGroupInput: [0.48, 0.40]
    RatingGroupInput: [0.48, 0.40]
```

The most similar is DateFieldInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateFieldInput](bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and be disabled, have a text field that can be hidden, and have a checkbox that can be hidden. | — |
| [DateRangeFieldInput](bits-ui-daterangefieldinput.md) | bits-ui | Svelte | 70.2 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in DateRangeFieldInput: what it is for. |
| [TimeRangeFieldInput](bits-ui-timerangefieldinput.md) | bits-ui | Svelte | 70.2 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in TimeRangeFieldInput: what it is for. |
| [CheckboxInput](bits-ui-checkboxinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one has a group that can carry a description, be disabled and carry a label. Not found in CheckboxInput: what it is for and what it is made of. |
| [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one has a group that can carry a description, be disabled and carry a label. Not found in DateFieldHiddenInput: what it is for and what it is made of. |
| [HiddenInput](bits-ui-hiddeninput.md) | bits-ui | Svelte | 67.6 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one has a group that can carry a description, be disabled and carry a label. Not found in HiddenInput: what it is for and what it is made of. |
| [RadioGroupInput](bits-ui-radiogroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one has a group that can carry a description, be disabled and carry a label. Not found in RadioGroupInput: what it is for and what it is made of. |
| [RatingGroupInput](bits-ui-ratinggroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one has a group that can carry a description, be disabled and carry a label. Not found in RatingGroupInput: what it is for and what it is made of. |
