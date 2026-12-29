---
name: IconToggleButtonImpl
repository: compose/material3
source: commonMain/androidx/compose/material3/IconButton.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 73.86
findings:
  - component description
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - input naming
  - no dead code
  - semantic elements
  - small files
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# IconToggleButtonImpl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconToggleButtonImpl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["IconToggleButtonImpl"]{0.7500, 1.0000, 0.8500, 0.0000, 0.4286, 0.6167, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: checked, onCheckedChange, modifier, enabled, colors, interactionSource, shape, content. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Unused code.** The component contains 16 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 1067 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositionLocalProvider"] --> c["IconToggleButtonImpl"]
```

## Similarity

```mermaid
quadrantChart
    title IconToggleButtonImpl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconToggleButtonImpl: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSwitch: [0.38, 0.64]
    Standalone: [0.38, 0.80]
    Switch: [0.38, 0.81]
    SwitchPair: [0.38, 0.34]
    SwitchLabelled: [0.34, 0.78]
    Checkbox: [0.33, 0.35]
    VerticalAlignmentExample: [0.30, 0.37]
    IconToggleButtonContrast: [0.29, 0.79]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both can be on or off, change a value and be disabled. | Not found in this one: what it is for. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both can be on or off, change a value and be disabled. | Not found in this one: what it is for. |
| [Switch](../rhodist-pilot-spark-android/spark-switch.md) | spark | Jetpack Compose | 92.2 | Both can be on or off, change a value and be disabled. | Not found in this one: what it is for. |
| [SwitchPair](../rhodist-pilot-spark-android/spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both can be on or off, change a value and be disabled. | Not found in this one: what it is for. |
| [SwitchLabelled](../rhodist-pilot-spark-android/spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both can be on or off, change a value and be disabled. | Only SwitchLabelled can show content. Not found in this one: what it is for. |
| [Checkbox](../rhodist-pilot-acme-design-system/acme-react-checkbox.md) | @acme/react | React | 64.8 | Both can be on or off, change a value and be disabled. | Only Checkbox has text that can show content. Not found in this one: what it is for. |
| [VerticalAlignmentExample](../rhodist-pilot-spark-android/spark-catalog-verticalalignmentexample.md) | spark-catalog | Jetpack Compose | 66.1 | Both can be on or off, change a value and be disabled. | Only VerticalAlignmentExample has text that can show content. Not found in either: what it is for. |
| [IconToggleButtonContrast](../rhodist-pilot-spark-android/spark-icontogglebuttoncontrast.md) | spark | Jetpack Compose | 91.1 | Both can be on or off, change a value and be disabled. | Only IconToggleButtonContrast can show content, and has text in a tooltip. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
