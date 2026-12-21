---
name: DateEntryContainer
repository: compose/material3
source: commonMain/androidx/compose/material3/DatePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 77.36
findings:
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - pluralization
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DateEntryContainer

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DateEntryContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DateEntryContainer"]{1.0000, 0.8000, 0.4286, 0.4286, 0.5750, 1.0000, 0.6667, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, title, headline, modeToggleButton, colors, headlineTextStyle, headerMinHeight, content. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 13 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1718 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: title (slot), headline (slot), modeToggleButton (slot), content (slot). _Effort: large._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DatePickerHeader"] --> c["DateEntryContainer"]
  p1["ProvideTextStyle"] --> c
  c --> u0["DatePicker"]
  c --> u1["DateRangePicker"]
```

**Components built on DateEntryContainer**

- [DatePicker](material3-datepicker.md)
- [DateRangePicker](material3-daterangepicker.md)

## Similarity

```mermaid
quadrantChart
    title DateEntryContainer
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DateEntryContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePicker: [0.41, 0.49]
    DateRangePicker: [0.41, 0.51]
    HorizontalDivider: [0.41, 0.53]
    VerticalDivider: [0.41, 0.45]
    Divider: [0.35, 0.40]
    AccordionMountAnimationTest: [0.32, 0.41]
    AccordionMultiTest: [0.32, 0.43]
    AccordionSingleForceMountTest: [0.32, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DatePicker](material3-datepicker.md) | material3 | Jetpack Compose | 76.9 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in either: what it is for. |
| [DateRangePicker](material3-daterangepicker.md) | material3 | Jetpack Compose | 78.2 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in either: what it is for. |
| [HorizontalDivider](../rhodist-pilot-spark-android/spark-horizontaldivider.md) | spark | Jetpack Compose | 78.9 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in this one: what it is for. |
| [VerticalDivider](../rhodist-pilot-spark-android/spark-verticaldivider.md) | spark | Jetpack Compose | 74.3 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in this one: what it is for. |
| [Divider](../rhodist-pilot-naive-ui/naive-ui-divider.md) | naive-ui | Vue | 71.2 | Both can appear only sometimes and show content, and have a separator. | Only this one has room for content. Only Divider has room for content in a separator. Not found in this one: what it is for. |
| [AccordionMountAnimationTest](../rhodist-pilot-bits-ui/tests-accordionmountanimationtest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMountAnimationTest: what it is for and what it is made of. |
| [AccordionMultiTest](../rhodist-pilot-bits-ui/tests-accordionmultitest.md) | tests | Svelte | 73.4 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionMultiTest: what it is for and what it is made of. |
| [AccordionSingleForceMountTest](../rhodist-pilot-bits-ui/tests-accordionsingleforcemounttest.md) | tests | Svelte | 72.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for. Not found in AccordionSingleForceMountTest: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
