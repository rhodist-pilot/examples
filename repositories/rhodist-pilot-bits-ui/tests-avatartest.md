---
name: AvatarTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/avatar/avatar-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 77.13
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AvatarTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["AvatarTest"]{1.0000, 1.0000, 0.7500, 0.0000, 0.7692, 1.0000, 1.0000, 1.0000, 0.0000, 0.7500, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: src. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Avatar.Fallback"] --> c["AvatarTest"]
  p1["Avatar.Image"] --> c
  p2["Avatar.Root"] --> c
```

## Similarity

```mermaid
quadrantChart
    title AvatarTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarTest: [0.69, 0.41]
    DateFieldTest: [0.69, 0.38]
    DatePickerTest: [0.69, 0.41]
    DateRangePickerTest: [0.69, 0.39]
    RangeCalendarTest: [0.69, 0.38]
    TimeFieldTest: [0.69, 0.38]
    LinkPreviewTest: [0.60, 0.39]
    MeterTest: [0.60, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarTest](tests-calendartest.md) | tests | Svelte | 71.6 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only CalendarTest can appear only sometimes and show content. |
| [DateFieldTest](tests-datefieldtest.md) | tests | Svelte | 70.1 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only DateFieldTest can appear only sometimes and show content. |
| [DatePickerTest](tests-datepickertest.md) | tests | Svelte | 72.0 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only DatePickerTest can appear only sometimes and show content. |
| [DateRangePickerTest](tests-daterangepickertest.md) | tests | Svelte | 70.6 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only DateRangePickerTest can appear only sometimes and show content. |
| [RangeCalendarTest](tests-rangecalendartest.md) | tests | Svelte | 70.1 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only RangeCalendarTest can appear only sometimes and show content. |
| [TimeFieldTest](tests-timefieldtest.md) | tests | Svelte | 70.1 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only TimeFieldTest can appear only sometimes and show content. |
| [LinkPreviewTest](tests-linkpreviewtest.md) | tests | Svelte | 70.8 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only LinkPreviewTest has a button that can show content. |
| [MeterTest](tests-metertest.md) | tests | Svelte | 78.5 | Both are mains. Both have a button that can be pressed, and have a button in a main and a main. | Only MeterTest has a button that can show content. |
