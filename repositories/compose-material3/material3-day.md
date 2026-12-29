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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: text, modifier, selected, onClick, animateChecked, enabled, today, inRange, description, colors. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Code Quality

- **Unfinished work.** The code contains 13 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 1718 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
