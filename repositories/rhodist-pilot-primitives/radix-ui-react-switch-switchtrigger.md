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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, \_\_scopeSwitch, onClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

#### Code Quality

- **File size.** The component is 350 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
