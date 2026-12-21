---
name: Switch
repository: rhodist-pilot/spark-web
source: packages/components/src/switch/Switch.tsx
framework: React
written or installed: written
owner: none
score: 82.93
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
very similar components: none
component version: 18.3.0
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
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Switch"]{1.0000, 1.0000, 0.7708, 0.7344, 0.8000, 0.1667, 0.9167, 0.8819, 1.0000, 0.1875, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 13 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, children, className, id, ref. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: checkedIcon (slot), uncheckedIcon (slot). _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["SwitchInput"] --> c["Switch"]
  p1["SwitchLabel"] --> c
  c --> u0["A11ySwitch"]
```

**Components built on Switch**

- [A11ySwitch](spark-a11yswitch.md)

## Similarity

```mermaid
quadrantChart
    title Switch
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Switch · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    SwitchInput: [0.69, 0.52]
    SwitchRoot: [0.64, 0.47]
    A11ySwitch: [0.61, 0.11]
    CheckboxBubbleInput: [0.38, 0.22]
    SwitchBubbleInput: [0.38, 0.23]
    Switch · playground-vue: [0.35, 0.04]
    Switch · bits-ui: [0.34, 0.33]
    Switch · headlessui/vue: [0.32, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SwitchInput](spark-ui-components-switchinput.md) | @spark-ui/components | React | 84.3 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Not found in this one: what it is for. |
| [SwitchRoot](../mui-base-ui/base-ui-react-switchroot.md) | @base-ui/react | React | 81.2 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Only this one has text that can show content. Not found in this one: what it is for. |
| [A11ySwitch](spark-a11yswitch.md) | spark | React | 59.7 | Both have a switch that can be read-only, react to focus and be required, and have a checkbox that can react to focus. | Only this one has a switch, text and room for content. Only A11ySwitch has a switch in a region, room for content in a region and text in a region. Not found in this one: what it is for. |
| [CheckboxBubbleInput](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](../rhodist-pilot-primitives/radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Not found in this one: what it is for. Not found in SwitchBubbleInput: what it is made of. |
| [Switch · playground-vue](../rhodist-pilot-headlessui/playground-vue-switch.md) | playground-vue | Vue | 55.6 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · playground-vue has a button that can change a value, has a switch that can carry a description, and has a checkbox that can be read-only. Not found in either: what it is for. |
| [Switch · bits-ui](../rhodist-pilot-bits-ui/bits-ui-switch.md) | bits-ui | Svelte | 72.7 | Both have a switch that can be required, show content and be pressed, and have a checkbox that can be hidden. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · bits-ui has a switch that can respond to keys, and has a text field that can be hidden and take focus. Not found in this one: what it is for. |
| [Switch · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-switch.md) | @headlessui/vue | Vue | 83.1 | Both have a switch that can carry a label, show content and be pressed, and have a checkbox that can work in a form. | Only this one has a switch that can be read-only and react to focus, and has a checkbox that can react to focus. Only Switch · @headlessui/vue has a switch that can carry a description and take focus, and has a checkbox that can be read-only. Not found in this one: what it is for. |
