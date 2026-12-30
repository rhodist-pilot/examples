---
name: ColorPickerTrigger
repository: rhodist-pilot/naive-ui
source: src/color-picker/src/ColorPickerTrigger.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.98
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ColorPickerTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorPickerTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ColorPickerTrigger"]{1.0000, 0.6857, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, value, hsla, disabled, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 16.1 KB of code from outside its repository, mostly from seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, hsla, onClick. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["ColorPickerTrigger"] --> u0["ColorPicker"]
```

**Components built on ColorPickerTrigger**

- [ColorPicker](naive-ui-colorpicker.md)

## Similarity

```mermaid
quadrantChart
    title ColorPickerTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorPickerTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionMultiTestControlled: [0.31, 0.68]
    AccordionSingleTestControlled: [0.31, 0.64]
    CalendarTest: [0.31, 0.58]
    DateFieldTest: [0.31, 0.55]
    DatePickerTest: [0.31, 0.58]
    DateRangePickerTest: [0.31, 0.56]
    RangeCalendarTest: [0.31, 0.55]
    TimeFieldTest: [0.31, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AccordionMultiTestControlled](../rhodist-pilot-bits-ui/tests-accordionmultitestcontrolled.md) | tests | Svelte | 77.5 | Both can be pressed, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AccordionSingleTestControlled](../rhodist-pilot-bits-ui/tests-accordionsingletestcontrolled.md) | tests | Svelte | 75.2 | Both can be pressed, appear only sometimes and show content. | Not found in this one: what it is for. |
| [CalendarTest](../rhodist-pilot-bits-ui/tests-calendartest.md) | tests | Svelte | 71.6 | Both can be pressed, appear only sometimes and show content. | Only CalendarTest has a button in a main. Not found in this one: what it is for. |
| [DateFieldTest](../rhodist-pilot-bits-ui/tests-datefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only DateFieldTest has a button in a main. Not found in this one: what it is for. |
| [DatePickerTest](../rhodist-pilot-bits-ui/tests-datepickertest.md) | tests | Svelte | 72.0 | Both can be pressed, appear only sometimes and show content. | Only DatePickerTest has a button in a main. Not found in this one: what it is for. |
| [DateRangePickerTest](../rhodist-pilot-bits-ui/tests-daterangepickertest.md) | tests | Svelte | 70.6 | Both can be pressed, appear only sometimes and show content. | Only DateRangePickerTest has a button in a main. Not found in this one: what it is for. |
| [RangeCalendarTest](../rhodist-pilot-bits-ui/tests-rangecalendartest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only RangeCalendarTest has a button in a main. Not found in this one: what it is for. |
| [TimeFieldTest](../rhodist-pilot-bits-ui/tests-timefieldtest.md) | tests | Svelte | 70.1 | Both can be pressed, appear only sometimes and show content. | Only TimeFieldTest has a button in a main. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
