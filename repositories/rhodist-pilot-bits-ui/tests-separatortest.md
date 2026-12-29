---
name: SeparatorTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/separator/separator-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 69.4
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SeparatorTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SeparatorTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SeparatorTest"]{1.0000, 0.5000, 0.0000, 0.4000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["Separator.Root"] --> c["SeparatorTest"]
```

## Similarity

```mermaid
quadrantChart
    title SeparatorTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SeparatorTest: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarMultiTest: [0.29, 0.46]
    DateRangeFieldTest: [0.29, 0.41]
    DialogAlertDialogNestedTest: [0.29, 0.51]
    DialogIntegrationTest: [0.29, 0.51]
    DialogNestedTest: [0.29, 0.51]
    DialogScrollbarGutterTest: [0.29, 0.51]
    DialogSingleFocusableTest: [0.29, 0.51]
    PopoverScrollJitterTest: [0.29, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CalendarMultiTest](tests-calendarmultitest.md) | tests | Svelte | 67.1 | Both are mains. Both have a main. | Only CalendarMultiTest can appear only sometimes and show content. |
| [DateRangeFieldTest](tests-daterangefieldtest.md) | tests | Svelte | 64.2 | Both are mains. Both have a main. | Only DateRangeFieldTest can appear only sometimes and show content. |
| [DialogAlertDialogNestedTest](tests-dialogalertdialognestedtest.md) | tests | Svelte | 70.2 | Both are mains. Both have a main. | — |
| [DialogIntegrationTest](tests-dialogintegrationtest.md) | tests | Svelte | 70.2 | Both are mains. Both have a main. | — |
| [DialogNestedTest](tests-dialognestedtest.md) | tests | Svelte | 70.2 | Both are mains. Both have a main. | — |
| [DialogScrollbarGutterTest](tests-dialogscrollbarguttertest.md) | tests | Svelte | 70.2 | Both are mains. Both have a main. | — |
| [DialogSingleFocusableTest](tests-dialogsinglefocusabletest.md) | tests | Svelte | 70.2 | Both are mains. Both have a main. | — |
| [PopoverScrollJitterTest](tests-popoverscrolljittertest.md) | tests | Svelte | 70.2 | Both are mains. Both have a main. | Only PopoverScrollJitterTest can show content. |
