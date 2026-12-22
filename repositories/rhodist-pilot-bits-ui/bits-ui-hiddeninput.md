---
name: HiddenInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/utilities/hidden-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 67.64
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - null tolerance
  - state coverage
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# HiddenInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title HiddenInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["HiddenInput"]{1.0000, 1.0000, 0.2500, 0.0714, 0.5385, 0.7857, 0.9167, 1.0000, 0.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: value. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 23.3 KB of code from outside its repository, most of it from svelte-toolbelt, inline-style-parser, style-to-object. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["HiddenInput"] --> u0["CheckboxInput"]
  c --> u1["DateFieldHiddenInput"]
  c --> u2["RadioGroupInput"]
  c --> u3["RatingGroupInput"]
  c --> u4["SelectHiddenInput"]
  c --> u5["SwitchInput"]
  c --> u6["TimeFieldHiddenInput"]
```

**Components built on HiddenInput**

- [CheckboxInput](bits-ui-checkboxinput.md)
- [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md)
- [RadioGroupInput](bits-ui-radiogroupinput.md)
- [RatingGroupInput](bits-ui-ratinggroupinput.md)
- [SelectHiddenInput](bits-ui-selecthiddeninput.md)
- [SwitchInput](bits-ui-switchinput.md)
- [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md)

## Similarity

```mermaid
quadrantChart
    title HiddenInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    HiddenInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.72, 0.43]
    DateFieldHiddenInput: [0.72, 0.43]
    RadioGroupInput: [0.72, 0.43]
    RatingGroupInput: [0.72, 0.43]
    SelectHiddenInput: [0.72, 0.38]
    SwitchInput: [0.72, 0.43]
    TimeFieldHiddenInput: [0.72, 0.43]
    Select: [0.72, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](bits-ui-checkboxinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [RadioGroupInput](bits-ui-radiogroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [RatingGroupInput](bits-ui-ratinggroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [SelectHiddenInput](bits-ui-selecthiddeninput.md) | bits-ui | Svelte | 60.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [SwitchInput](bits-ui-switchinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [Select](bits-ui-select.md) | bits-ui | Svelte | 63.0 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only Select can show content. Not found in this one: what it is for and what it is made of. Not found in Select: what it is for. |
