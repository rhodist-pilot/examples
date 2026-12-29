---
name: SwitchTrigger
repository: rhodist-pilot/primitives
source: packages/react/switch/src/switch.tsx
framework: React
written or installed: written
owner: none
score: 66.11
findings:
  - component description
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - simple functions
  - small files
  - spacing tokens
  - state coverage
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.4.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SwitchTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SwitchTrigger"]{0.8800, 0.2743, 0.8333, 0.0714, 0.7692, 0.7857, 0.9736, 1.0000, 0.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, \_\_scopeSwitch, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### Code Quality

- **File size.** The component is 350 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.button"] --> c["SwitchTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title SwitchTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    ReactSwitch: [0.60, 0.63]
    IconToggleButton: [0.56, 0.84]
    SvelteSwitch: [0.55, 0.69]
    Switch · rc-component/switch: [0.55, 0.71]
    SparkSwitch: [0.55, 0.77]
    Standalone: [0.55, 0.93]
    Switch · spark: [0.55, 0.93]
    SwitchPair: [0.55, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ReactSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can hold a value, be required and be disabled. |
| [IconToggleButton](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, be disabled, change a value and be on or off. | Only this one has a switch that can hold a value, be required and be pressed. Only IconToggleButton has room for content in a switch. |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can hold a value, be required and be disabled. Only SvelteSwitch has room for content in a switch. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can show content, be disabled, be pressed and change a value. | Only this one has a switch that can hold a value and be required. Only Switch · @rc-component/switch has a switch that can respond to keys, has text that can show content, and has text in a switch. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can hold a value, be required and show content. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can hold a value, be required and show content. |
| [Switch · spark](../rhodist-pilot-spark-android/spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can hold a value, be required and show content. |
| [SwitchPair](../rhodist-pilot-spark-android/spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can hold a value, be required and show content. |
