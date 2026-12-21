---
name: Slider
repository: rhodist-pilot/spark-web
source: packages/components/src/slider/Slider.tsx
framework: React
written or installed: written
owner: none
score: 83.15
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - no debug output
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - ChipGroup
  - Dropdown.Group
  - MenuFilterGroup
  - MenuGroupPlain
  - SelectGroup
  - SliderRoot
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Slider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Slider"]{1.0000, 1.0000, 0.8591, 0.7411, 0.8000, 0.1667, 0.6750, 0.8819, 1.0000, 0.4286, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 16. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, intent, children, className. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseSlider.Root"] --> c["Slider"]
  p1["SliderContext"] --> c
  c --> u0["A11ySlider"]
```

**Components built on Slider**

- [A11ySlider](spark-a11yslider.md)

## Similarity

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.81, 0.44]
    MenuFilterGroup: [0.81, 0.43]
    MenuGroupPlain: [0.81, 0.31]
    SelectGroup: [0.81, 0.49]
    SliderRoot: [0.81, 0.48]
    BadgeGroup: [0.78, 0.42]
    ChipGroup: [0.78, 0.55]
    Dropdown.Group: [0.78, 0.44]
```

The most similar is CheckboxGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 79.5 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. |
| [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md) | @base-ui/react | React | 71.6 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. |
| [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) | @base-ui/react | React | 82.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. |
| [SliderRoot](../mui-base-ui/base-ui-react-sliderroot.md) | @base-ui/react | React | 81.7 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. Only BadgeGroup has room for content in a group. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. Only ChipGroup has room for content in a group. |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content. | Only this one has room for content. Only Dropdown.Group has room for content in a group. |
