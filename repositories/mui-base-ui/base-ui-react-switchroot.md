---
name: SwitchRoot
repository: mui/base-ui
source: switch/root/SwitchRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.44
findings:
  - component description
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
rhodist version: source-104857db1256
---

# SwitchRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SwitchRoot"]{0.9286, 1.0000, 0.8188, 0.5378, 0.8572, 0.7792, 1.0000, 0.3529, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: aria-labelledby. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 6 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SwitchRoot.mjs:36`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SwitchRoot.mjs:48`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SwitchRoot.mjs:51`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 37.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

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
    SwitchInput: [0.80, 0.53]
    Switch · spark-ui/components: [0.64, 0.51]
    A11ySwitch: [0.58, 0.12]
    Switch · headlessui/vue: [0.54, 0.51]
    Switch · bits-ui: [0.52, 0.34]
    SwitchTrigger: [0.48, 0.23]
    Switch · naive-ui: [0.43, 0.24]
    Toggle: [0.41, 0.73]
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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
