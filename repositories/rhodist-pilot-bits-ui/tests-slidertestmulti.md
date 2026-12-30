---
name: SliderTestMulti
repository: rhodist-pilot/bits-ui
source: tests/src/tests/slider/slider-test-multi.svelte
framework: Svelte
written or installed: written
owner: none
score: 65.55
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SliderTestMulti

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderTestMulti
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SliderTestMulti"]{1.0000, 0.2857, 0.0000, 0.7400, 1.0000, 1.0000, 1.0000, 0.0000, 0.2143, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, min, max, step, resetMin, resetMax, resetStep. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: value, min, max, step, resetMin, resetMax, resetStep. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `slider-test-multi.svelte:30`: Expected expression to be used

### Impact

```mermaid
flowchart LR
  p0["Slider.Range"] --> c["SliderTestMulti"]
  p1["Slider.Root"] --> c
  p2["Slider.Thumb"] --> c
  p3["Slider.Tick"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SliderTestMulti
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderTestMulti: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderManyStepsTest: [0.55, 0.55]
    SliderRangeTest: [0.55, 0.46]
    SliderTestWithLabels: [0.53, 0.52]
    MenubarTest: [0.51, 0.56]
    CalendarMultiTest: [0.47, 0.53]
    DateRangeFieldTest: [0.47, 0.48]
    SelectScrollButtonsTest: [0.47, 0.62]
    SelectScrollJumpTest: [0.47, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderManyStepsTest](tests-slidermanystepstest.md) | tests | Svelte | 68.6 | Both are mains. Both can appear only sometimes, and have text in a main and a main. | — |
| [SliderRangeTest](tests-sliderrangetest.md) | tests | Svelte | 63.3 | Both are mains. Both can appear only sometimes, and have text in a main and a main. | — |
| [SliderTestWithLabels](tests-slidertestwithlabels.md) | tests | Svelte | 66.8 | Both are mains. Both can appear only sometimes, and have text in a main and a main. | Only SliderTestWithLabels can show content. |
| [MenubarTest](tests-menubartest.md) | tests | Svelte | 69.0 | Both are mains. Both can appear only sometimes, and have text in a main and a main. | Only MenubarTest has a button in a main. |
| [CalendarMultiTest](tests-calendarmultitest.md) | tests | Svelte | 67.1 | Both are mains. Both can appear only sometimes, and have a main. | Only this one has text in a main. Only CalendarMultiTest can show content. |
| [DateRangeFieldTest](tests-daterangefieldtest.md) | tests | Svelte | 64.2 | Both are mains. Both can appear only sometimes, and have a main. | Only this one has text in a main. Only DateRangeFieldTest can show content. |
| [SelectScrollButtonsTest](tests-selectscrollbuttonstest.md) | tests | Svelte | 73.0 | Both are mains. Both can appear only sometimes, and have a main. | Only this one has text in a main. Only SelectScrollButtonsTest can show content. |
| [SelectScrollJumpTest](tests-selectscrolljumptest.md) | tests | Svelte | 72.6 | Both are mains. Both can appear only sometimes, and have a main. | Only this one has text in a main. Only SelectScrollJumpTest can show content. |
