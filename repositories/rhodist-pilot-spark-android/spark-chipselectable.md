---
name: ChipSelectable
repository: rhodist-pilot/spark-android
source: spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt
framework: Jetpack Compose
written or installed: written
owner: "@soulcramer, @leboncoin/android"
score: 89.87
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - simple functions
  - small files
  - tree shakability
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 5.1.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ChipSelectable

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ChipSelectable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ChipSelectable"]{1.0000, 1.0000, 0.7446, 0.8991, 0.8923, 0.3334, 0.8083, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: leadingIcon (slot), trailingIcon (slot), content (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **File size.** The component is 1248 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: leadingIcon, trailingIcon. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ChipContent"] --> c["ChipSelectable"]
  p1["SparkChipSelectable"] --> c
  c --> u0["ChipSelection"]
  c --> u1["ConfiguredChip"]
```

**Components built on ChipSelectable**

- [ChipSelection](spark-catalog-chipselection.md)
- [ConfiguredChip](spark-catalog-configuredchip.md)

## Similarity

```mermaid
quadrantChart
    title ChipSelectable
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ChipSelectable: [0.93, 0.50] radius: 8, color: #1a7f37
    Tab · material3: [0.35, 0.42]
    SparkTab: [0.31, 0.45]
    Tab · spark: [0.29, 0.49]
    CalendarCell: [0.28, 0.15]
    RangeCalendarCell: [0.28, 0.15]
    ConfiguredChip: [0.26, 0.21]
    TimeInput: [0.25, 0.34]
    TimeInputImpl: [0.25, 0.12]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tab · material3](../compose-material3/material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and appear only sometimes. | Not found in this one: what it is for. |
| [SparkTab](spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [Tab · spark](spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Only this one can appear only sometimes. Not found in this one: what it is for. |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled, appear only sometimes and show content. | Only this one can be pressed. Not found in this one: what it is for. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled, appear only sometimes and show content. | Only this one can be pressed. Not found in this one: what it is for. |
| [ConfiguredChip](spark-catalog-configuredchip.md) | spark-catalog | Jetpack Compose | 72.3 | Both can be selected, be disabled, be pressed and appear only sometimes. | Not found in either: what it is for. |
| [TimeInput](../compose-material3/material3-timeinput.md) | material3 | Jetpack Compose | 80.2 | Both can be selected, be pressed, appear only sometimes and show content. | Only this one can be disabled. Only TimeInput has text in a button. Not found in either: what it is for. |
| [TimeInputImpl](../compose-material3/material3-timeinputimpl.md) | material3 | Jetpack Compose | 67.0 | Both can be selected, be pressed, appear only sometimes and show content. | Only this one can be disabled. Only TimeInputImpl has text in a button. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
