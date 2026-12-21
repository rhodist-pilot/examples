---
name: DateRangePicker
repository: compose/material3
source: commonMain/androidx/compose/material3/DateRangePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 78.17
findings:
  - component description
  - empty state handling
  - few runtime dependencies
  - few todos
  - input naming
  - loading state handling
  - pluralization
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# DateRangePicker

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DateRangePicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["DateRangePicker"]{1.0000, 0.8333, 0.5714, 0.5477, 0.8125, 1.0000, 0.0000, 0.6000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **File size.** The component is 750 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: title (slot), headline (slot). _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DateEntryContainer"] --> c["DateRangePicker"]
  p1["SwitchableDateEntryContent"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DateRangePicker
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DateRangePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    DateEntryContainer: [0.41, 0.49]
    DatePicker: [0.41, 0.48]
    HorizontalDivider: [0.41, 0.51]
    VerticalDivider: [0.41, 0.44]
    Divider: [0.35, 0.38]
    AccordionMountAnimationTest: [0.32, 0.40]
    AccordionMultiTest: [0.32, 0.42]
    AccordionSingleForceMountTest: [0.32, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateEntryContainer](material3-dateentrycontainer.md) | material3 | Jetpack Compose | 77.4 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in either: what it is for. |
| [DatePicker](material3-datepicker.md) | material3 | Jetpack Compose | 76.9 | Both can appear only sometimes and show content, and have a separator and room for content. | Not found in either: what it is for. |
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
