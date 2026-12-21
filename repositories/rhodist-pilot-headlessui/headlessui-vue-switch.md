---
name: Switch
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/switch/switch.ts
framework: Vue
written or installed: written
owner: none
score: 83.07
findings:
  - component description
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Switch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Switch"]{1.0000, 1.0000, 0.9445, 0.0714, 0.8000, 1.0000, 1.0000, 1.0000, 0.6000, 0.7000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, modelValue, defaultChecked, form, name, value, id, disabled, tabIndex, onUpdate:modelValue. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["Switch · @headlessui/vue"]
  c --> u0["Form"]
  c --> u1["Switch · playground-vue"]
  c --> u2["Tabs"]
```

**Components built on Switch**

- [Form](playground-vue-form.md)
- [Switch · playground-vue](playground-vue-switch.md)
- [Tabs](playground-vue-tabs.md)

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch · playground-vue: [0.63, 0.04]
    SwitchRoot: [0.54, 0.47]
    Toggle · fixture/feature-angular-host: [0.50, 0.72]
    SwitchInput: [0.49, 0.52]
    Switch · naive-ui: [0.48, 0.23]
    Switch · bits-ui: [0.45, 0.33]
    Toggle · fixture/feature-webcomponents-host: [0.44, 0.71]
    WaSwitch: [0.41, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Switch · playground-vue](playground-vue-switch.md) | playground-vue | Vue | 55.6 | Both have a switch that can carry a description, take focus and respond to keys, and have a checkbox that can be read-only. | Only Switch · playground-vue has a button that can change a value and hold a value, and has text. Not found in Switch · playground-vue: what it is for. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 81.2 | Both are switches. Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a switch that can carry a description and take focus, and has a checkbox that can be read-only. Only SwitchRoot has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [Toggle · @fixture/feature-angular-host](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can take focus, respond to keys, carry a label and show content. | Only this one has a switch that can carry a description, and has a checkbox that can be read-only and work in a form. Only Toggle · @fixture/feature-angular-host has a switch that can be disabled and change a value, and has text that can be hidden. |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both are switches. Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a switch that can carry a description and take focus, and has a checkbox that can be read-only. Only SwitchInput has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [Switch · naive-ui](../rhodist-pilot-naive-ui/naive-ui-switch.md) | naive-ui | Vue | 66.8 | Both are switches. Both have a switch that can take focus, respond to keys, be pressed and be on or off. | Only this one has a switch that can carry a description and carry a label, and has a checkbox that can be read-only. Only Switch · naive-ui has a switch that can react to focus and change a value, and has an image that can carry a label. |
| [Switch · bits-ui](../rhodist-pilot-bits-ui/bits-ui-switch.md) | bits-ui | Svelte | 72.7 | Both are switches. Both have a switch that can respond to keys, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can carry a description and take focus, and has a checkbox that can be read-only. Only Switch · bits-ui has a switch that can be required and be disabled, and has a text field that can be hidden. |
| [Toggle · @fixture/feature-webcomponents-host](../rhodist-pilot-known-components/fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both are switches. Both have a switch that can take focus, respond to keys, carry a label and be pressed. | Only this one has a switch that can carry a description, and has a checkbox that can be read-only and work in a form. Only Toggle · @fixture/feature-webcomponents-host has a switch that can be disabled and change a value, and has text in a switch. |
| [WaSwitch](../rhodist-pilot-webawesome/awesome-me-webawesome-waswitch.md) | @awesome.me/webawesome | Lit | 77.2 | Both are switches. Both have a switch that can carry a description, respond to keys, carry a label and be pressed. | Only this one has a checkbox that can be read-only and work in a form, and has a switch that can take focus. Only WaSwitch has a switch that can work in a form, hold a value and be required. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
