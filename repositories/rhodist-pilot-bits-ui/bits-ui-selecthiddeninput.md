---
name: SelectHiddenInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/select/components/select-hidden-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 60.51
findings:
  - component description
  - composed content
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

# SelectHiddenInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectHiddenInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SelectHiddenInput"]{1.0000, 0.6000, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, autocomplete. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 77.7 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["HiddenInput"] --> c["SelectHiddenInput"]
  c --> u0["Select"]
```

**Components built on SelectHiddenInput**

- [Select](bits-ui-select.md)

## Similarity

```mermaid
quadrantChart
    title SelectHiddenInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectHiddenInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.72, 0.55]
    DateFieldHiddenInput: [0.72, 0.55]
    HiddenInput: [0.72, 0.62]
    RadioGroupInput: [0.72, 0.55]
    RatingGroupInput: [0.72, 0.55]
    SwitchInput: [0.72, 0.55]
    TimeFieldHiddenInput: [0.72, 0.55]
    Select: [0.72, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](bits-ui-checkboxinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [HiddenInput](bits-ui-hiddeninput.md) | bits-ui | Svelte | 67.6 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [RadioGroupInput](bits-ui-radiogroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [RatingGroupInput](bits-ui-ratinggroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [SwitchInput](bits-ui-switchinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Not found in either: what it is for and what it is made of. |
| [Select](bits-ui-select.md) | bits-ui | Svelte | 63.0 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only Select can show content. Not found in this one: what it is for and what it is made of. Not found in Select: what it is for. |
