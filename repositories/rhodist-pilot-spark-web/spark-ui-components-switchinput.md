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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, className, ref, children. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: checkedIcon (slot), uncheckedIcon (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
