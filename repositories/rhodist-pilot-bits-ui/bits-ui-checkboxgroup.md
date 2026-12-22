---
name: CheckboxGroup
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/checkbox/components/checkbox-group.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 67.02
findings:
  - component description
  - edge case coverage
  - element access
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - BadgeGroup
  - ChipGroup
  - Combobox.Group
  - Dropdown.Group
  - MenuCheckboxGroup
  - MenuGroup
  - SelectGroup
  - Slider
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CheckboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CheckboxGroup"]{1.0000, 1.0000, 0.7571, 0.2429, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.1500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, id, children, child. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title CheckboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuCheckboxGroup: [0.85, 0.49]
    MenuGroup: [0.85, 0.46]
    SelectGroup: [0.85, 0.46]
    Combobox.Group: [0.83, 0.72]
    BadgeGroup: [0.78, 0.69]
    ChipGroup: [0.78, 0.82]
    Dropdown.Group: [0.78, 0.71]
    Slider: [0.76, 0.77]
```

The most similar is MenuCheckboxGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [MenuGroup](bits-ui-menugroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [SelectGroup](bits-ui-selectgroup.md) | bits-ui | Svelte | 64.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | — |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content, and have room for content in a group. | Only this one can appear only sometimes, and has room for content. |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content, and have room for content. | Only this one can appear only sometimes, and has room for content in a group. |
