---
name: SwitchRoot
repository: mui/base-ui
source: switch/root/SwitchRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.21
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - simple functions
very similar components:
  - SwitchInput
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SwitchRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SwitchRoot"]{0.9286, 1.0000, 0.8188, 0.5378, 0.8572, 0.7792, 1.0000, 0.3529, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-labelledby. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 6 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `SwitchRoot.mjs:36`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SwitchRoot.mjs:48`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SwitchRoot.mjs:51`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 37619 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SwitchRootContext.Provider"] --> c["SwitchRoot"]
  c --> u0["SwitchInput"]
```

**Components built on SwitchRoot**

- [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md)

## Similarity

```mermaid
quadrantChart
    title SwitchRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchInput: [0.80, 0.55]
    Switch · spark-ui/components: [0.64, 0.53]
    A11ySwitch: [0.58, 0.14]
    Switch · headlessui/vue: [0.54, 0.53]
    Switch · bits-ui: [0.52, 0.36]
    SwitchTrigger: [0.48, 0.25]
    Switch · naive-ui: [0.43, 0.26]
    Toggle: [0.41, 0.75]
```

The most similar is SwitchInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchInput](../rhodist-pilot-spark-web/spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both are switches. Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Only SwitchInput has text that can show content. |
| [Switch · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-switch.md) | @spark-ui/components | React | 82.9 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Only Switch · @spark-ui/components has text that can show content. Not found in Switch · @spark-ui/components: what it is for. |
| [A11ySwitch](../rhodist-pilot-spark-web/spark-a11yswitch.md) | spark | React | 59.7 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | This one is a switch and A11ySwitch is a region. Only A11ySwitch has text that can show content, and has a switch in a region and room for content in a region. |
| [Switch · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both are switches. Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · @headlessui/vue has a switch that can carry a description and take focus, and has a checkbox that can be read-only. |
| [Switch · bits-ui](../rhodist-pilot-bits-ui/bits-ui-switch.md) | bits-ui | Svelte | 72.7 | Both are switches. Both have a switch that can be required, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · bits-ui has a switch that can respond to keys, and has a text field that can be hidden and take focus. |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can be required, show content, be pressed and change a value. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [Switch · naive-ui](../rhodist-pilot-naive-ui/naive-ui-switch.md) | naive-ui | Vue | 66.8 | Both are switches. Both have a switch that can react to focus, be pressed, change a value and be on or off. | Only this one has a switch that can be read-only and be required, and has a checkbox that can react to focus. Only Switch · naive-ui has a switch that can take focus and respond to keys, and has an image that can carry a label. |
| [Toggle](../rhodist-pilot-known-components/fixture-feature-angular-host-toggle.md) | @fixture/feature-angular-host | Angular | 96.2 | Both are switches. Both have a switch that can carry a label, show content, be pressed and change a value. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Toggle has a switch that can take focus and respond to keys, and has text that can be hidden. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
