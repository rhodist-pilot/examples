---
name: Toggle
repository: rhodist-pilot/known-components
source: feature-angular-host/src/toggle/toggle.component.ts
framework: Angular
written or installed: written
owner: none
score: 96.23
findings:
  - controlled uncontrolled support
  - edge case coverage
  - form integration
  - visual regression baseline
very similar components: none
component version: 1.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Toggle

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toggle"]{1.0000, 1.0000, 0.9375, 1.0000, 0.8308, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toggle · fixture/feature-angular-host: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · fixture/feature-webcomponents-host: [0.71, 0.49]
    Switch · rc-component/switch: [0.60, 0.20]
    Switch · naive-ui: [0.58, 0.03]
    IconToggleButton: [0.57, 0.34]
    SvelteSwitch: [0.56, 0.19]
    Switch · bits-ui: [0.53, 0.11]
    ReactSwitch: [0.50, 0.13]
    SwitchTrigger: [0.50, 0.03]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @fixture/feature-webcomponents-host](fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both are switches. Both have a switch that can take focus, respond to keys, carry a label and be disabled. | Only this one has a switch that can show content, has text that can be hidden, and has room for content in a switch. Only Toggle · @fixture/feature-webcomponents-host has text in a switch. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can respond to keys, show content, be disabled and be pressed. | Only this one has a switch that can take focus and carry a label, and has text that can be hidden. Only Switch · @rc-component/switch has text that can show content, and has text in a switch. |
| [Switch · naive-ui](../rhodist-pilot-naive-ui/naive-ui-switch.md) | naive-ui | Vue | 66.8 | Both are switches. Both have a switch that can take focus, respond to keys, be pressed and change a value. | Only this one has a switch that can carry a label, show content and be disabled. Only Switch · naive-ui can appear only sometimes, has a switch that can react to focus, and has an image that can carry a label. |
| [IconToggleButton](../rhodist-pilot-spark-android/spark-icontogglebutton.md) | spark | Jetpack Compose | 86.5 | Both are switches. Both have a switch that can show content, be disabled, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [SvelteSwitch](fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [Switch · bits-ui](../rhodist-pilot-bits-ui/bits-ui-switch.md) | bits-ui | Svelte | 72.7 | Both are switches. Both have a switch that can respond to keys, show content, be disabled and be pressed. | Only this one has a switch that can take focus and carry a label, and has text that can be hidden. Only Switch · bits-ui has a switch that can be required, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [ReactSwitch](fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both have a switch that can show content, be pressed, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can show content, be disabled, be pressed and change a value. | Only this one has a switch that can take focus, respond to keys and carry a label. Only SwitchTrigger has a switch that can hold a value and be required. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
