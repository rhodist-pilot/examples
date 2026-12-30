---
name: ReactSwitch
repository: rhodist-pilot/known-components
source: feature-stated-role/src/ReactSwitch.tsx
framework: React
written or installed: written
owner: none
score: 73.91
findings:
  - changelog
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - form integration
  - input defaults
  - keyboard operability
  - null tolerance
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - SvelteSwitch
component version: 1.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ReactSwitch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ReactSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ReactSwitch"]{0.8800, 1.0000, 0.7500, 0.4286, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ReactSwitch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ReactSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    SvelteSwitch: [0.83, 0.56]
    IconToggleButton · material3: [0.69, 0.65]
    SparkToggle: [0.62, 0.62]
    ColorSchemeConfigurationItemView: [0.61, 0.71]
    ToggleConfigurationItemView: [0.61, 0.60]
    SwitchTrigger: [0.60, 0.37]
    IconToggleButton · spark: [0.59, 0.71]
    Switch: [0.58, 0.58]
```

The most similar is SvelteSwitch. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SvelteSwitch](fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only SvelteSwitch has room for content in a switch. |
| [IconToggleButton · material3](../compose-material3/material3-icontogglebutton.md) | material3 | Jetpack Compose | 82.7 | Both are switches. Both have a switch that can show content, change a value and be on or off. | Only this one has a switch that can be pressed. Only IconToggleButton · material3 has room for content in a switch. |
| [SparkToggle](../rhodist-pilot-spark-ios/sparkcomponentselectioncontrols-sparktoggle.md) | SparkComponentSelectionControls | SwiftUI | 80.9 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content and be pressed. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content and be pressed. Only ColorSchemeConfigurationItemView can appear only sometimes. |
| [ToggleConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both have a switch that can change a value and be on or off. | Only this one has a switch that can show content and be pressed. Only ToggleConfigurationItemView can appear only sometimes. |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only SwitchTrigger has a switch that can hold a value, be required and be disabled. |
| [IconToggleButton · spark](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, change a value and be on or off. | Only this one has a switch that can be pressed. Only IconToggleButton · spark has a switch that can be disabled, and has room for content in a switch. |
| [Switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only Switch has a switch that can respond to keys and be disabled, and has text that can show content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
