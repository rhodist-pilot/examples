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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 23.3 KB of code from outside its repository, mostly from svelte-toolbelt, inline-style-parser, style-to-object. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
