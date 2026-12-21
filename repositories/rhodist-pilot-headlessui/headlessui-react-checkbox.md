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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, value, disabled, indeterminate, checked, defaultChecked, autoFocus, form, name, onChange, tabIndex, id. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default, disabled. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 55.3 KB of code from outside its repository, most of it from @react-aria/interactions, @react-aria/utils, @react-aria/focus. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 34315 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
