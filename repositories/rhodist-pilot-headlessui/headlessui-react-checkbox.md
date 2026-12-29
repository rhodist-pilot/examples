---
name: Checkbox
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/checkbox/checkbox.tsx
framework: React
written or installed: written
owner: none
score: 78.47
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Checkbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Checkbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Checkbox"]{1.0000, 0.8563, 0.0714, 0.7692, 0.8572, 0.9000, 1.0000, 0.6429, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, value, disabled, indeterminate, checked, defaultChecked, autoFocus, form, name, onChange, tabIndex, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default, disabled. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 55.3 KB of code from outside its repository, mostly from @react-aria/interactions, @react-aria/utils, @react-aria/focus. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 34.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormFields"] --> c["Checkbox"]
```

## Similarity

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Combobox: [0.46, 0.36]
    FormFields: [0.46, 0.24]
    Listbox: [0.46, 0.45]
    RadioGroup: [0.46, 0.49]
    Switch: [0.46, 0.50]
    BorderBeam: [0.33, 0.44]
    BorderBeamEffect: [0.33, 0.43]
    NavigationMenuIndicator: [0.33, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Combobox](headlessui-react-combobox.md) | @headlessui/react | React | 70.3 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [FormFields](headlessui-react-formfields.md) | @headlessui/react | React | 62.7 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Listbox](headlessui-react-listbox.md) | @headlessui/react | React | 75.7 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [RadioGroup](headlessui-react-radiogroup.md) | @headlessui/react | React | 77.6 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Switch](headlessui-react-switch.md) | @headlessui/react | React | 78.2 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [BorderBeam](../rhodist-pilot-ant-design/antd-borderbeam.md) | antd | React | 74.8 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in BorderBeam: what it is for and what it is made of. |
| [BorderBeamEffect](../rhodist-pilot-ant-design/antd-borderbeameffect.md) | antd | React | 74.5 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in BorderBeamEffect: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in NavigationMenuIndicator: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
