---
name: SwitchInput
repository: rhodist-pilot/spark-web
source: packages/components/src/switch/SwitchInput.tsx
framework: React
written or installed: written
owner: none
score: 84.25
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - SwitchRoot
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SwitchInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SwitchInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SwitchInput"]{1.0000, 1.0000, 0.7852, 0.7458, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: size, className, ref, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input naming.** Inputs that don't follow the organization's naming convention: checkedIcon (slot), uncheckedIcon (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BaseSwitch.Root"] --> c["SwitchInput"]
  p1["BaseSwitch.Thumb"] --> c
  p2["Slot"] --> c
  c --> u0["Switch"]
```

**Components built on SwitchInput**

- [Switch](spark-ui-components-switch.md)

## Similarity

```mermaid
quadrantChart
    title SwitchInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SwitchInput: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchRoot: [0.80, 0.47]
    Switch · spark-ui/components: [0.69, 0.48]
    A11ySwitch: [0.61, 0.09]
    Switch · bits-ui: [0.49, 0.31]
    Switch · headlessui/vue: [0.49, 0.48]
    SwitchTrigger: [0.43, 0.20]
    WaSwitch: [0.40, 0.38]
    Switch · naive-ui: [0.39, 0.21]
```

The most similar is SwitchRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 82.4 | Both are switches. Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Only this one has text that can show content. |
| [Switch · @spark-ui/components](spark-ui-components-switch.md) | @spark-ui/components | React | 82.9 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Not found in Switch · @spark-ui/components: what it is for. |
| [A11ySwitch](spark-a11yswitch.md) | spark | React | 59.7 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | This one is a switch and A11ySwitch is a region. Only this one has text. Only A11ySwitch has a switch in a region, room for content in a region and text in a region. |
| [Switch · bits-ui](../rhodist-pilot-bits-ui/bits-ui-switch.md) | bits-ui | Svelte | 72.7 | Both are switches. Both have a switch that can be required, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · bits-ui has a switch that can respond to keys, and has a text field that can be hidden and take focus. |
| [Switch · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both are switches. Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · @headlessui/vue has a switch that can carry a description and take focus, and has a checkbox that can be read-only. |
| [SwitchTrigger](../rhodist-pilot-primitives/radix-ui-react-switch-switchtrigger.md) | @radix-ui/react-switch | React | 66.1 | Both are switches. Both have a switch that can be required, show content, be pressed and change a value. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. |
| [WaSwitch](../rhodist-pilot-webawesome/awesome-me-webawesome-waswitch.md) | @awesome.me/webawesome | Lit | 77.2 | Both are switches. Both have a switch that can be required, carry a label, be pressed and be on or off. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only WaSwitch has a switch that can carry a description and respond to keys, and has a switch in text. |
| [Switch · naive-ui](../rhodist-pilot-naive-ui/naive-ui-switch.md) | naive-ui | Vue | 66.8 | Both are switches. Both have a switch that can react to focus, be pressed, change a value and be on or off. | Only this one has a switch that can be read-only and be required, and has a checkbox that can react to focus. Only Switch · naive-ui has a switch that can take focus and respond to keys, and has an image that can carry a label. |
