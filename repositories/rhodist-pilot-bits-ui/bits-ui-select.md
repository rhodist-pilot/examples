---
name: Select
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/select/components/select.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 63.03
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Select

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Select
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Select"]{1.0000, 0.7056, 0.2809, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.3666, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: value, onValueChange, type, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 33.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 82.0 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayer"] --> c["Select"]
  p1["SelectHiddenInput"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Select
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Select: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.72, 0.51]
    DateFieldHiddenInput: [0.72, 0.51]
    HiddenInput: [0.72, 0.58]
    RadioGroupInput: [0.72, 0.51]
    RatingGroupInput: [0.72, 0.51]
    SelectHiddenInput: [0.72, 0.46]
    SwitchInput: [0.72, 0.51]
    TimeFieldHiddenInput: [0.72, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](bits-ui-checkboxinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in CheckboxInput: what it is for and what it is made of. |
| [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in DateFieldHiddenInput: what it is for and what it is made of. |
| [HiddenInput](bits-ui-hiddeninput.md) | bits-ui | Svelte | 67.6 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in HiddenInput: what it is for and what it is made of. |
| [RadioGroupInput](bits-ui-radiogroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in RadioGroupInput: what it is for and what it is made of. |
| [RatingGroupInput](bits-ui-ratinggroupinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in RatingGroupInput: what it is for and what it is made of. |
| [SelectHiddenInput](bits-ui-selecthiddeninput.md) | bits-ui | Svelte | 60.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in SelectHiddenInput: what it is for and what it is made of. |
| [SwitchInput](bits-ui-switchinput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in SwitchInput: what it is for and what it is made of. |
| [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) | bits-ui | Svelte | 63.5 | Both have a text field that can be hidden, and have a checkbox that can be hidden, hold a value and take focus. | Only this one can show content. Not found in this one: what it is for. Not found in TimeFieldHiddenInput: what it is for and what it is made of. |
