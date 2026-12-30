---
name: AnimatingChipContent
repository: compose/material3
source: commonMain/androidx/compose/material3/Chip.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 56.97
findings:
  - component description
  - element access
  - error containment
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - input documentation
  - input naming
  - loading state handling
  - locale aware formatting
  - simple functions
  - small files
  - spacing tokens
  - style overrides
  - theme compatibility
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# AnimatingChipContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AnimatingChipContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AnimatingChipContent"]{0.5957, 0.6000, 0.0000, 0.4286, 0.6958, 1.0000, 0.6000, 0.5000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: label, labelTextStyle, labelColor, leadingIcon, avatar, trailingIcon, leadingIconColor, trailingIconColor, minHeight, paddingValues. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: label (slot), leadingIcon (slot), avatar (slot), trailingIcon (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **File size.** The component is 1875 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["AnimatedVisibility"] --> c["AnimatingChipContent"]
  p1["CompositionLocalProvider"] --> c
  c --> u0["SelectableChip"]
```

**Components built on AnimatingChipContent**

- [SelectableChip](material3-selectablechip.md)

## Similarity

```mermaid
quadrantChart
    title AnimatingChipContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AnimatingChipContent: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.76]
    Affix: [0.14, 0.65]
    Ai: [0.14, 0.97]
    AlertDescription: [0.14, 0.47]
    AlertDialog: [0.14, 0.73]
    AlertDialog.Body: [0.14, 0.86]
    AlertDialogProvider: [0.14, 0.95]
    AnimatedButtons: [0.14, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
