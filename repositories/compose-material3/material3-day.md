---
name: Day
repository: compose/material3
source: commonMain/androidx/compose/material3/DatePicker.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 69.33
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - input documentation
  - loading state handling
  - pluralization
  - semantic elements
  - simple functions
  - small files
  - text overflow handling
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Day

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Day
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Day"]{0.7500, 1.0000, 0.8571, 0.0000, 0.4286, 0.5750, 1.0000, 0.5714, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, modifier, selected, onClick, animateChecked, enabled, today, inRange, description, colors. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 13 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 1718 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Day
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Day: [0.93, 0.50] radius: 8, color: #1a7f37
    Year: [0.37, 0.51]
    Tab · spark: [0.33, 0.83]
    SparkTab: [0.31, 0.79]
    Tab · material3: [0.30, 0.77]
    CatalogTab: [0.28, 0.37]
    InputChip: [0.26, 0.72]
    LeadingIconTab: [0.26, 0.60]
    SegmentWrapper: [0.26, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Year](material3-year.md) | material3 | Jetpack Compose | 70.2 | Both can be selected, be disabled and be pressed, and have text that can show content. | Not found in either: what it is for. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Only this one has text. Only Tab · spark has room for content in a tab. Not found in this one: what it is for. |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Only this one has text that can show content. Only SparkTab has room for content in a tab. Not found in this one: what it is for. |
| [Tab · material3](material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and show content. | Only this one has text that can show content. Only Tab · material3 can appear only sometimes, and has room for content in a tab. Not found in this one: what it is for. |
| [CatalogTab](../rhodist-pilot-spark-android/spark-catalog-catalogtab.md) | spark-catalog | Jetpack Compose | 61.8 | Both can be selected and be pressed, and have text. | Only this one can be disabled, and has text that can show content. Not found in this one: what it is for. |
| [InputChip](material3-inputchip.md) | material3 | Jetpack Compose | 82.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [LeadingIconTab](material3-leadingicontab.md) | material3 | Jetpack Compose | 75.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [SegmentWrapper](../rhodist-pilot-spark-android/spark-segmentwrapper.md) | spark | Jetpack Compose | 72.1 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
