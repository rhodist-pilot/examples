---
name: Switch
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/switch/components/switch.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 72.74
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Switch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Switch"]{1.0000, 1.0000, 0.7659, 0.2273, 0.0000, 0.7857, 0.9167, 1.0000, 0.7273, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: child, children, ref, id, type. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.5 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["SwitchInput"] --> c["Switch"]
```

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle: [0.53, 0.89]
    SwitchRoot: [0.52, 0.66]
    SwitchTrigger: [0.51, 0.39]
    SwitchInput: [0.49, 0.69]
    Switch · rc-component/switch: [0.46, 0.60]
    IconToggleButton: [0.45, 0.73]
    Switch · headlessui/vue: [0.45, 0.67]
    SvelteSwitch: [0.45, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can respond to keys, show content, be disabled and be pressed. | Only this one has a switch that can be required, has a text field that can be hidden, and has a checkbox that can be hidden. Only Toggle has a switch that can take focus and carry a label, and has text that can be hidden. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 82.4 | Both are switches. Both have a switch that can be required, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can respond to keys, and has a text field that can be hidden and take focus. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can be required, show content, be disabled and be pressed. | Only this one has a switch that can respond to keys, has a text field that can be hidden, and has a checkbox that can be hidden. Only SwitchTrigger has a switch that can hold a value. |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both are switches. Both have a switch that can be required, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can respond to keys, and has a text field that can be hidden and take focus. Only SwitchInput has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can respond to keys, show content, be disabled and be pressed. | Only this one has a switch that can be required, has a text field that can be hidden, and has a checkbox that can be hidden. Only Switch · @rc-component/switch has text that can show content, and has text in a switch. |
| [IconToggleButton](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, be disabled, change a value and be on or off. | Only this one has a switch that can be required, respond to keys and be pressed. |
| [Switch · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both are switches. Both have a switch that can respond to keys, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can be required and be disabled, and has a text field that can be hidden. Only Switch · @headlessui/vue has a switch that can carry a description and take focus, and has a checkbox that can be read-only. |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can be required, respond to keys and be disabled. |
