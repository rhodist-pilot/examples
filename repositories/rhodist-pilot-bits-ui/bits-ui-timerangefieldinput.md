---
name: TimeRangeFieldInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/time-range-field/components/time-range-field-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 70.17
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
rhodist version: source-28849daf2d67
---

# TimeRangeFieldInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TimeRangeFieldInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TimeRangeFieldInput"]{1.0000, 1.0000, 0.7333, 0.1667, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 46409 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 83.7 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 7826 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["TimeFieldHiddenInput"] --> c["TimeRangeFieldInput"]
```

## Similarity

```mermaid
quadrantChart
    title TimeRangeFieldInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TimeRangeFieldInput: [0.93, 0.50] radius: 8, color: #1a7f37
    DateFieldInput: [0.62, 0.49]
    TimeFieldInput: [0.62, 0.49]
    CheckboxInput: [0.57, 0.39]
    DateFieldHiddenInput: [0.57, 0.39]
    HiddenInput: [0.57, 0.46]
    RadioGroupInput: [0.57, 0.39]
    RatingGroupInput: [0.57, 0.39]
    SelectHiddenInput: [0.57, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateFieldInput](bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in this one: what it is for. |
| [TimeFieldInput](bits-ui-timefieldinput.md) | bits-ui | Svelte | 69.8 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in this one: what it is for. |
| [CheckboxInput](bits-ui-checkboxinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can carry a description, be disabled and carry a label. Not found in this one: what it is for. Not found in CheckboxInput: what it is for and what it is made of. |
| [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can carry a description, be disabled and carry a label. Not found in this one: what it is for. Not found in DateFieldHiddenInput: what it is for and what it is made of. |
| [HiddenInput](bits-ui-hiddeninput.md) | bits-ui | Svelte | 67.6 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can carry a description, be disabled and carry a label. Not found in this one: what it is for. Not found in HiddenInput: what it is for and what it is made of. |
| [RadioGroupInput](bits-ui-radiogroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can carry a description, be disabled and carry a label. Not found in this one: what it is for. Not found in RadioGroupInput: what it is for and what it is made of. |
| [RatingGroupInput](bits-ui-ratinggroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can carry a description, be disabled and carry a label. Not found in this one: what it is for. Not found in RatingGroupInput: what it is for and what it is made of. |
| [SelectHiddenInput](bits-ui-selecthiddeninput.md) | bits-ui | Svelte | 60.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can carry a description, be disabled and carry a label. Not found in this one: what it is for. Not found in SelectHiddenInput: what it is for and what it is made of. |
