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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Dead code.** Remove the 16 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **File size.** The component is 1067 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 3 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
