---
name: LeadingIconTab
repository: compose/material3
source: commonMain/androidx/compose/material3/Tab.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 75.4
findings:
  - component description
  - controlled uncontrolled support
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - semantic elements
  - simple functions
  - small files
  - spacing tokens
  - theme compatibility
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# LeadingIconTab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title LeadingIconTab
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["LeadingIconTab"]{0.7500, 0.5600, 0.7667, 0.5714, 0.5477, 0.6250, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **Unfinished work.** The code contains 5 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 1190 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: text (slot), icon (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ProvideTextStyle"] --> c["LeadingIconTab"]
  p1["TabTransition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title LeadingIconTab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    LeadingIconTab: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTab: [0.33, 0.69]
    Tab · material3: [0.31, 0.67]
    Tab · spark: [0.30, 0.73]
    Day: [0.26, 0.40]
    SelectableChip: [0.26, 0.37]
    Year: [0.26, 0.41]
    CalendarCell: [0.25, 0.39]
    RangeCalendarCell: [0.25, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkTab](../rhodist-pilot-spark-android/spark-sparktab.md) | spark | Jetpack Compose | 86.9 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Tab · material3](material3-tab.md) | material3 | Jetpack Compose | 85.3 | Both can be selected, be disabled, be pressed and show content. | Only Tab · material3 can appear only sometimes. Not found in this one: what it is for. |
| [Tab · spark](../rhodist-pilot-spark-android/spark-tab.md) | spark | Jetpack Compose | 89.1 | Both can be selected, be disabled, be pressed and show content. | Not found in this one: what it is for. |
| [Day](material3-day.md) | material3 | Jetpack Compose | 69.3 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [SelectableChip](material3-selectablechip.md) | material3 | Jetpack Compose | 67.4 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [Year](material3-year.md) | material3 | Jetpack Compose | 70.2 | Both can be selected, be disabled, be pressed and show content. | Not found in either: what it is for. |
| [CalendarCell](../rhodist-pilot-bits-ui/bits-ui-calendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled and show content. | Only this one can be pressed. Only CalendarCell can appear only sometimes. Not found in this one: what it is for. |
| [RangeCalendarCell](../rhodist-pilot-bits-ui/bits-ui-rangecalendarcell.md) | bits-ui | Svelte | 69.1 | Both can be selected, be disabled and show content. | Only this one can be pressed. Only RangeCalendarCell can appear only sometimes. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
