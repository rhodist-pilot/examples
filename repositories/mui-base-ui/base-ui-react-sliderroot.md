---
name: SliderRoot
repository: mui/base-ui
source: slider/root/SliderRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.74
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - simple functions
very similar components:
  - BadgeGroup
  - CheckboxGroup
  - ChipGroup
  - Dropdown.Group
  - MenuFilterGroup
  - MenuGroupPlain
  - SelectGroup
  - Slider
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SliderRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SliderRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["SliderRoot"]{1.0000, 1.0000, 1.0000, 0.0000, 0.8572, 0.7667, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SliderRoot.mjs:42`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SliderRoot.mjs:49`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SliderRoot.mjs:62`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 35.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeList"] --> c["SliderRoot"]
  p1["SliderRootContext.Provider"] --> c
  c --> u0["Slider"]
```

**Components built on SliderRoot**

- [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md)

## Similarity

```mermaid
quadrantChart
    title SliderRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SliderRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup: [0.84, 0.49]
    MenuFilterGroup: [0.84, 0.45]
    MenuGroupPlain: [0.84, 0.35]
    SelectGroup: [0.84, 0.53]
    Slider: [0.81, 0.52]
    BadgeGroup: [0.79, 0.45]
    ChipGroup: [0.79, 0.58]
    Dropdown.Group: [0.79, 0.47]
```

The most similar is CheckboxGroup. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup](base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both are groups. Both have a group that can carry a label and show content. | — |
| [MenuFilterGroup](base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both are groups. Both have a group that can carry a label and show content. | — |
| [MenuGroupPlain](base-ui-react-menugroupplain.md) | @base-ui/react | React | 72.6 | Both are groups. Both have a group that can carry a label and show content. | — |
| [SelectGroup](base-ui-react-selectgroup.md) | @base-ui/react | React | 83.8 | Both are groups. Both have a group that can carry a label and show content. | — |
| [Slider](../rhodist-pilot-spark-web/spark-ui-components-slider.md) | @spark-ui/components | React | 83.2 | Both are groups. Both have a group that can carry a label and show content. | Only Slider has room for content. |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both are groups. Both have a group that can carry a label and show content. | Only BadgeGroup has room for content in a group. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both are groups. Both have a group that can carry a label and show content. | Only ChipGroup has room for content in a group. |
| [Dropdown.Group](../rhodist-pilot-spark-web/spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both are groups. Both have a group that can carry a label and show content. | Only Dropdown.Group has room for content in a group. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
