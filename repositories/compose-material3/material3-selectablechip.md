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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: selected, modifier, onClick, enabled, label, labelTextStyle, leadingIcon, avatar, trailingIcon, shape, colors, elevation, border, minHeight, paddingValues, interactionSource. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot), leadingIcon (slot), avatar (slot), trailingIcon (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **File size.** The component is 1875 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
