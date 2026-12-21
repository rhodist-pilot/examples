---
name: Toggle
repository: rhodist-pilot/known-components
source: feature-webcomponents-host/src/Toggle/Toggle.ts
framework: Web Components
written or installed: written
owner: none
score: 95.46
findings:
  - composed content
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
  curve c["Toggle"]{1.0000, 1.0000, 1.0000, 1.0000, 0.8000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Toggle
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toggle · fixture/feature-webcomponents-host: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · fixture/feature-angular-host: [0.71, 0.51]
    Switch · rc-component/switch: [0.68, 0.22]
    Switch · naive-ui: [0.58, 0.03]
    SparkSwitch: [0.48, 0.28]
    Standalone: [0.48, 0.44]
    Switch · spark: [0.48, 0.45]
    SwitchPair: [0.48, 0.03]
    SwitchLabelled: [0.47, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @fixture/feature-angular-host](fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can take focus, respond to keys, carry a label and be disabled. | Only this one has text in a switch. Only Toggle · @fixture/feature-angular-host has a switch that can show content, has text that can be hidden, and has room for content in a switch. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can respond to keys, be disabled, be pressed and change a value. | Only this one has a switch that can take focus and carry a label. Only Switch · @rc-component/switch has a switch that can show content, and has text that can show content. |
| [Switch · naive-ui](../rhodist-pilot-naive-ui/naive-ui-switch.md) | naive-ui | Vue | 66.8 | Both are switches. Both have a switch that can take focus, respond to keys, be pressed and change a value. | Only this one has a switch that can carry a label and be disabled, and has text in a switch. Only Switch · naive-ui can be hidden, has a switch that can react to focus, and has an image that can carry a label. |
| [SparkSwitch](../rhodist-pilot-spark-android/spark-sparkswitch.md) | spark | Jetpack Compose | 82.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [Standalone](../rhodist-pilot-spark-android/spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md) | spark | Jetpack Compose | 91.9 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [Switch · spark](../rhodist-pilot-spark-android/spark-switch.md) | spark | Jetpack Compose | 92.2 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [SwitchPair](../rhodist-pilot-spark-android/spark-catalog-switchpair.md) | spark-catalog | Jetpack Compose | 64.4 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. |
| [SwitchLabelled](../rhodist-pilot-spark-android/spark-switchlabelled.md) | spark | Jetpack Compose | 91.0 | Both are switches. Both have a switch that can be disabled, change a value and be on or off. | Only this one has a switch that can take focus, respond to keys and carry a label. Only SwitchLabelled can show content, and has room for content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
