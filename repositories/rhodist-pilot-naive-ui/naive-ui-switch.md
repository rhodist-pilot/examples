---
name: Switch
repository: rhodist-pilot/naive-ui
source: src/switch/src/Switch.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.81
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - deprecation hygiene
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Switch

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Switch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Switch"]{1.0000, 1.0000, 0.6570, 0.2143, 0.0000, 0.5000, 0.7500, 1.0000, 0.7857, 0.6000, 0.6667, 1.0000}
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
- **Input documentation.** Undocumented inputs: size, value, loading, defaultValue, disabled, round, onUpdate:value, onUpdateValue, checkedValue, uncheckedValue, railStyle, rubberBand, spinProps, onChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 102.7 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 41.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: size, value, defaultValue, disabled, onUpdate:value, onUpdateValue, checkedValue, uncheckedValue, railStyle, spinProps, onChange. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: onChange. Mark each one as deprecated and name its replacement. _Effort: small._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 435 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseLoading"] --> c["Switch"]
  p1["NIconSwitchTransition"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Toggle · fixture/feature-angular-host: [0.58, 0.97]
    Toggle · fixture/feature-webcomponents-host: [0.58, 0.97]
    ReactSwitch: [0.51, 0.62]
    Switch · rc-component/switch: [0.49, 0.69]
    Switch · headlessui/vue: [0.48, 0.77]
    ColorSchemeConfigurationItemView: [0.47, 0.83]
    ToggleConfigurationItemView: [0.47, 0.72]
    SvelteSwitch: [0.47, 0.68]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Toggle · @fixture/feature-angular-host](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can take focus, respond to keys, be pressed and change a value. | Only this one can appear only sometimes, has a switch that can react to focus, and has an image that can carry a label. Only Toggle · @fixture/feature-angular-host has a switch that can carry a label, show content and be disabled. |
| [Toggle · @fixture/feature-webcomponents-host](../rhodist-pilot-known-components/fixture-feature-webcomponents-host-toggle.md) | @fixture/feature-webcomponents-host | Web Components | 95.5 | Both are switches. Both have a switch that can take focus, respond to keys, be pressed and change a value. | Only this one can be hidden, has a switch that can react to focus, and has an image that can carry a label. Only Toggle · @fixture/feature-webcomponents-host has a switch that can carry a label and be disabled, and has text in a switch. |
| [ReactSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-reactswitch.md) | @fixture/feature-stated-role | React | 73.9 | Both are switches. Both have a switch that can be pressed, change a value and be on or off. | Only this one has a switch that can react to focus, take focus and respond to keys. Only ReactSwitch has a switch that can show content. |
| [Switch · @rc-component/switch](../react-component-switch/rc-component-switch-switch.md) | @rc-component/switch | React | 78.5 | Both are switches. Both have a switch that can respond to keys, be pressed, change a value and be on or off. | Only this one can be hidden, and has a switch that can react to focus and take focus. Only Switch · @rc-component/switch has a switch that can show content and be disabled, and has text that can show content. |
| [Switch · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both are switches. Both have a switch that can take focus, respond to keys, be pressed and be on or off. | Only this one has a switch that can react to focus and change a value, and has an image that can carry a label. Only Switch · @headlessui/vue has a switch that can carry a description and carry a label, and has a checkbox that can be read-only. |
| [ColorSchemeConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colorschemeconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are switches. Both can appear only sometimes, and have a switch that can change a value and be on or off. | Only this one has a switch that can react to focus, take focus and respond to keys. |
| [ToggleConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-toggleconfigurationitemview.md) | SparkDemo | SwiftUI | 79.8 | Both are switches. Both can appear only sometimes, and have a switch that can change a value and be on or off. | Only this one has a switch that can react to focus, take focus and respond to keys. |
| [SvelteSwitch](../rhodist-pilot-known-components/fixture-feature-stated-role-svelteswitch.md) | @fixture/feature-stated-role | Svelte | 77.6 | Both are switches. Both have a switch that can be pressed, change a value and be on or off. | Only this one has a switch that can react to focus, take focus and respond to keys. Only SvelteSwitch has a switch that can show content, and has room for content in a switch. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
