---
name: IconToggleButton
repository: compose/material3
source: commonMain/androidx/compose/material3/IconButton.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 82.73
findings:
  - component description
  - controlled uncontrolled support
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - labels from page
  - no dead code
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# IconToggleButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title IconToggleButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["IconToggleButton"]{0.8125, 1.0000, 0.8438, 0.5714, 0.5477, 0.6167, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **Unused code.** The component contains 16 pieces of code that can never run or that nothing uses. Remove it. _Effort: small._
- **File size.** The component is 1067 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 3 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: content (slot). Rename them to match. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title IconToggleButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    IconToggleButton · material3: [0.93, 0.50] radius: 8, color: #1a7f37
    SvelteSwitch: [0.74, 0.41]
    IconToggleButton · spark: [0.73, 0.56]
    ReactSwitch: [0.69, 0.35]
    SparkToggle: [0.67, 0.47]
    ColorSchemeConfigurationItemView: [0.66, 0.57]
    ToggleConfigurationItemView: [0.66, 0.45]
    SwitchLabelled: [0.60, 0.64]
    SparkSwitch: [0.56, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can show content, change a value and be on or off, and have room for content in a switch. | Only SvelteSwitch has a switch that can be pressed. |
| [IconToggleButton · spark](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, change a value and be on or off, and have room for content in a switch. | Only IconToggleButton · spark has a switch that can be disabled. |
| [ReactSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both have a switch that can show content, change a value and be on or off. | Only this one has room for content in a switch. Only ReactSwitch has a switch that can be pressed. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content, and has room for content in a switch. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content, and has room for content in a switch. Only ColorSchemeConfigurationItemView can appear only sometimes. |
| [ToggleConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content, and has room for content in a switch. Only ToggleConfigurationItemView can appear only sometimes. |
| [SwitchLabelled](../rhodist-pilot-spark-android/spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both are switches. Both can show content, and have a switch that can change a value and be on or off. | Only this one has room for content in a switch. Only SwitchLabelled has a switch that can be disabled, and has room for content. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content, and has room for content in a switch. Only SparkSwitch has a switch that can be disabled. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
