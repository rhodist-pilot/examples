---
name: SelectableChip
repository: compose/material3
source: commonMain/androidx/compose/material3/Chip.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 67.39
findings:
  - component description
  - controlled uncontrolled support
  - error containment
  - few inputs
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SelectableChip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectableChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectableChip"]{0.8333, 1.0000, 0.6571, 0.0000, 0.4286, 0.6958, 1.0000, 0.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selected, modifier, onClick, enabled, label, labelTextStyle, leadingIcon, avatar, trailingIcon, shape, colors, elevation, border, minHeight, paddingValues, interactionSource. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: label (slot), leadingIcon (slot), avatar (slot), trailingIcon (slot). _Effort: large._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **File size.** The component is 1875 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatingChipContent"] --> c["SelectableChip"]
  c --> u0["InputChip"]
```

**Components built on SelectableChip**

- [InputChip](material3-inputchip.md)

## Similarity

```mermaid
quadrantChart
    title SelectableChip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectableChip: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.37, 0.83]
    Tab · material3: [0.34, 0.80]
    Tab · spark: [0.33, 0.86]
    InputChip: [0.26, 0.75]
    LeadingIconTab: [0.26, 0.63]
    SegmentWrapper: [0.26, 0.58]
    SparkChipSelectable: [0.26, 0.80]
    Day: [0.25, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Tab · material3](material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and show content. | Only Tab · material3 can appear only sometimes. Not found in this one: what it is for. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [InputChip](material3-inputchip.md) | material3 | Jetpack Compose | 82.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [LeadingIconTab](material3-leadingicontab.md) | material3 | Jetpack Compose | 75.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [SegmentWrapper](../rhodist-pilot-spark-android/spark-segmentwrapper.md) | spark | Jetpack Compose | 72.1 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [SparkChipSelectable](../rhodist-pilot-spark-android/spark-sparkchipselectable.md) | spark | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [Day](material3-day.md) | material3 | Jetpack Compose | 69.3 | Both can be selected, be disabled, be pressed and show content. | Only Day has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
