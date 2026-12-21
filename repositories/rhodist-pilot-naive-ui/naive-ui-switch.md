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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, value, loading, defaultValue, disabled, round, onUpdate:value, onUpdateValue, checkedValue, uncheckedValue, railStyle, rubberBand, spinProps, onChange. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 102.7 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 41873 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: size, value, defaultValue, disabled, onUpdate:value, onUpdateValue, checkedValue, uncheckedValue, railStyle, spinProps, onChange. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: onChange. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 435 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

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
