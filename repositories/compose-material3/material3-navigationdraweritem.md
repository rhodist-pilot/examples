---
name: NavigationDrawerItem
repository: compose/material3
source: commonMain/androidx/compose/material3/NavigationDrawer.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 81.59
findings:
  - component description
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - loading state handling
  - semantic elements
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NavigationDrawerItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationDrawerItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NavigationDrawerItem"]{0.8333, 1.0000, 0.7143, 0.5714, 0.5477, 0.7808, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: label (slot), icon (slot), badge (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **File size.** The component is 864 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["NavigationDrawerItem"]
```

## Similarity

```mermaid
quadrantChart
    title NavigationDrawerItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationDrawerItem: [0.93, 0.50] radius: 8, color: #1a7f37
    CatalogTab: [0.32, 0.17]
    TimeInput: [0.29, 0.48]
    TimeInputImpl: [0.29, 0.26]
    HorizontalPeriodToggle: [0.25, 0.32]
    PeriodToggleImpl: [0.25, 0.33]
    ToggleItem: [0.25, 0.29]
    VerticalPeriodToggle: [0.25, 0.32]
    Tab: [0.22, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both can be selected and be pressed. | Only this one can appear only sometimes. Only CatalogTab has text in a tab. Not found in this one: what it is for. |
| [TimeInput](material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both can be selected, be pressed and appear only sometimes. | Only TimeInput has a button that can show content, and has text in a button. Not found in either: what it is for. |
| [TimeInputImpl](material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both can be selected, be pressed and appear only sometimes. | Only TimeInputImpl has a button that can show content, and has text in a button. Not found in either: what it is for. |
| [HorizontalPeriodToggle](material3-horizontalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both can be selected and be pressed. | Only this one can appear only sometimes. Only HorizontalPeriodToggle has a button that can show content, and has text in a button. Not found in either: what it is for. |
| [PeriodToggleImpl](material3-periodtoggleimpl.md) | material3 | Jetpack Compose | 71.4 | Both can be selected and be pressed. | Only this one can appear only sometimes. Only PeriodToggleImpl has a button that can show content, and has text in a button. Not found in either: what it is for. |
| [ToggleItem](material3-toggleitem.md) | material3 | Jetpack Compose | 69.1 | Both can be selected and be pressed. | Only this one can appear only sometimes. Only ToggleItem has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [VerticalPeriodToggle](material3-verticalperiodtoggle.md) | material3 | Jetpack Compose | 70.9 | Both can be selected and be pressed. | Only this one can appear only sometimes. Only VerticalPeriodToggle has a button that can show content, and has text in a button. Not found in either: what it is for. |
| [Tab](material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be pressed and appear only sometimes. | Only Tab can show content, has a tab that can be disabled, and has room for content in a tab. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
