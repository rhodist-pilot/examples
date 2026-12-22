---
name: SvelteSwitch
repository: rhodist-pilot/known-components
source: feature-stated-role/src/SvelteSwitch.svelte
framework: Svelte
written or installed: written
owner: none
score: 77.57
findings:
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - form integration
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - ReactSwitch
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SvelteSwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SvelteSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SvelteSwitch"]{1.0000, 1.0000, 0.7857, 0.4286, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SvelteSwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SvelteSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    ReactSwitch: [0.83, 0.44]
    IconToggleButton · material3: [0.74, 0.59]
    IconToggleButton · spark: [0.65, 0.65]
    SparkToggle: [0.57, 0.56]
    Switch: [0.57, 0.52]
    ColorSchemeConfigurationItemView: [0.56, 0.65]
    ToggleConfigurationItemView: [0.56, 0.54]
    Toggle: [0.56, 0.81]
```

The most similar is ReactSwitch. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ReactSwitch](fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has room for content in a switch. |
| [IconToggleButton · material3](../compose-material3/material3-icontogglebutton.md) | material3 | Jetpack Compose | 82.7 | Both are switches. Both have a switch that can show content, change a value and be on or off, and have room for content in a switch. | Only this one has a switch that can be pressed. |
| [IconToggleButton · spark](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, change a value and be on or off, and have room for content in a switch. | Only this one has a switch that can be pressed. Only IconToggleButton · spark has a switch that can be disabled. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content and be pressed, and has room for content in a switch. |
| [Switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has room for content in a switch. Only Switch has a switch that can respond to keys and be disabled, and has text that can show content. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content and be pressed, and has room for content in a switch. Only ColorSchemeConfigurationItemView can appear only sometimes. |
| [ToggleConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content and be pressed, and has room for content in a switch. Only ToggleConfigurationItemView can appear only sometimes. |
| [Toggle](fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only Toggle has a switch that can take focus, respond to keys and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
