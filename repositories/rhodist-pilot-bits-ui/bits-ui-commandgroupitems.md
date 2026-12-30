---
name: CommandGroupItems
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/command/components/command-group-items.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.49
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CommandGroupItems

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommandGroupItems
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CommandGroupItems"]{1.0000, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref, children, child. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: id, ref, children, child. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.1 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CommandGroupItems
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommandGroupItems: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.70, 0.54]
    MenuCheckboxGroup: [0.70, 0.54]
    MenuGroup: [0.70, 0.50]
    SelectGroup: [0.70, 0.50]
    Combobox.Group: [0.68, 0.76]
    BadgeGroup: [0.63, 0.73]
    ChipGroup: [0.63, 0.86]
    Dropdown.Group: [0.63, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both have a group that can carry a label and show content, and have room for content in a group. | Not found in this one: what it is for. |
| [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both have a group that can carry a label and show content, and have room for content in a group. | Not found in this one: what it is for. |
| [MenuGroup](bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both have a group that can carry a label and show content, and have room for content in a group. | Not found in this one: what it is for. |
| [SelectGroup](bits-ui-selectgroup.md) | bits-ui | Svelte | 64.5 | Both have a group that can carry a label and show content, and have room for content in a group. | Not found in this one: what it is for. |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has room for content. Not found in this one: what it is for. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. Not found in this one: what it is for. |
