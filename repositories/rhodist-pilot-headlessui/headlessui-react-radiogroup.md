---
name: RadioGroup
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/radio-group/radio-group.tsx
framework: React
written or installed: written
owner: none
score: 77.61
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RadioGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioGroup"]{1.0000, 0.8429, 0.0714, 0.8308, 0.8572, 0.7697, 1.0000, 1.0000, 0.4167, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, value, defaultValue, onChange, by, disabled, form, name, id, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 514 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `radio-group.tsx:206`: React Hook useMemo has a missing dependency: 'compare'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 55.3 KB of code from outside its repository, mostly from @react-aria/interactions, @react-aria/utils, @react-aria/focus. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 49.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FormFields"] --> c["RadioGroup"]
  p1["RadioGroupActionsContext.Provider"] --> c
  p2["RadioGroupDataContext.Provider"] --> c
  c --> u0["App"]
  c --> u1["Home"]
```

**Components built on RadioGroup**

- [App](playground-react-playgrounds-react-page-examples-combinations-form-app.md)
- [Home](playground-react-playgrounds-react-page-examples-radio-group-radio-group-home.md)

## Similarity

```mermaid
quadrantChart
    title RadioGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox: [0.46, 0.51]
    Combobox: [0.46, 0.38]
    FormFields: [0.46, 0.25]
    Listbox: [0.46, 0.47]
    Switch: [0.46, 0.51]
    BorderBeam: [0.33, 0.45]
    BorderBeamEffect: [0.33, 0.45]
    NavigationMenuIndicator: [0.33, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox](headlessui-react-checkbox.md) | @headlessui/react | React | 78.5 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Combobox](headlessui-react-combobox.md) | @headlessui/react | React | 70.3 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [FormFields](headlessui-react-formfields.md) | @headlessui/react | React | 62.7 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Listbox](headlessui-react-listbox.md) | @headlessui/react | React | 75.7 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [Switch](headlessui-react-switch.md) | @headlessui/react | React | 78.2 | Both can be read-only, appear elsewhere on the page, be hidden and appear only sometimes. | Not found in either: what it is for. |
| [BorderBeam](../rhodist-pilot-ant-design/antd-borderbeam.md) | antd | React | 74.8 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in BorderBeam: what it is for and what it is made of. |
| [BorderBeamEffect](../rhodist-pilot-ant-design/antd-borderbeameffect.md) | antd | React | 74.5 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in BorderBeamEffect: what it is for and what it is made of. |
| [NavigationMenuIndicator](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuindicator.md) | @radix-ui/react-navigation-menu | React | 74.2 | Both can appear elsewhere on the page, be hidden, appear only sometimes and show content. | Only this one can be read-only. Not found in this one: what it is for. Not found in NavigationMenuIndicator: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
