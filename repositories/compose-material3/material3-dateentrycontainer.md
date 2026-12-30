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
rhodist version: source-253f0ffe9790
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

- **Input documentation.** Undocumented inputs: modifier, title, headline, modeToggleButton, colors, headlineTextStyle, headerMinHeight, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Unfinished work.** The code contains 13 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 1718 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: title (slot), headline (slot), modeToggleButton (slot), content (slot). Rename them to match. _Effort: large._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
