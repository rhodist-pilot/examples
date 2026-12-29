---
name: CalendarMultiTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/calendar/calendar-multi-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 67.1
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - translatable text
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CalendarMultiTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CalendarMultiTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CalendarMultiTest"]{1.0000, 0.2667, 0.0000, 0.7800, 1.0000, 1.0000, 1.0000, 0.0000, 0.4167, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: placeholder, value, type. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: placeholder, value, type. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Calendar.Cell"] --> c["CalendarMultiTest"]
  p1["Calendar.Day"] --> c
  p2["Calendar.Grid"] --> c
  p3["Calendar.GridBody"] --> c
  p4["Calendar.GridHead"] --> c
  p5["Calendar.GridRow"] --> c
  p6["Calendar.HeadCell"] --> c
  p7["Calendar.Header"] --> c
  p8["Calendar.Heading"] --> c
  p9["Calendar.NextButton"] --> c
  p10["2 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title CalendarMultiTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CalendarMultiTest: [0.93, 0.50] radius: 8, color: #1a7f37
    DateRangeFieldTest: [0.56, 0.45]
    SelectScrollButtonsTest: [0.56, 0.60]
    SelectScrollJumpTest: [0.56, 0.59]
    SelectSettlingContentTest: [0.56, 0.59]
    TimeRangeFieldTest: [0.56, 0.45]
    SliderTestWithLabels: [0.50, 0.50]
    SliderManyStepsTest: [0.47, 0.53]
    SliderRangeTest: [0.47, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateRangeFieldTest](tests-daterangefieldtest.md) | tests | Svelte | 64.2 | Both are mains. Both can appear only sometimes and show content, and have a main. | — |
| [SelectScrollButtonsTest](tests-selectscrollbuttonstest.md) | tests | Svelte | 73.0 | Both are mains. Both can appear only sometimes and show content, and have a main. | — |
| [SelectScrollJumpTest](tests-selectscrolljumptest.md) | tests | Svelte | 72.6 | Both are mains. Both can appear only sometimes and show content, and have a main. | — |
| [SelectSettlingContentTest](tests-selectsettlingcontenttest.md) | tests | Svelte | 72.6 | Both are mains. Both can appear only sometimes and show content, and have a main. | — |
| [TimeRangeFieldTest](tests-timerangefieldtest.md) | tests | Svelte | 64.2 | Both are mains. Both can appear only sometimes and show content, and have a main. | — |
| [SliderTestWithLabels](tests-slidertestwithlabels.md) | tests | Svelte | 66.8 | Both are mains. Both can appear only sometimes and show content, and have a main. | Only SliderTestWithLabels has text in a main. |
| [SliderManyStepsTest](tests-slidermanystepstest.md) | tests | Svelte | 68.6 | Both are mains. Both can appear only sometimes, and have a main. | Only this one can show content. Only SliderManyStepsTest has text in a main. |
| [SliderRangeTest](tests-sliderrangetest.md) | tests | Svelte | 63.3 | Both are mains. Both can appear only sometimes, and have a main. | Only this one can show content. Only SliderRangeTest has text in a main. |
