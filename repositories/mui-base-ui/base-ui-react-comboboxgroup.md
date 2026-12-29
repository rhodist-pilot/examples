---
name: ComboboxGroup
repository: mui/base-ui
source: combobox/group/ComboboxGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 78.95
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ComboboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxGroup"]{0.5000, 1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ComboboxGroup.mjs:18`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxGroup.mjs:19`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ComboboxGroup.mjs:20`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["ComboboxGroupContext.Provider"] --> c["ComboboxGroup"]
  p1["GroupCollectionProvider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ComboboxGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ComboboxGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion.ItemContent: [0.26, 0.51]
    AccordionPanel: [0.26, 0.48]
    Avatar.OnlineBadge: [0.26, 0.56]
    Badge · antd: [0.26, 0.50]
    Badge · spark-ui/components: [0.26, 0.50]
    Callout: [0.26, 0.66]
    CheckboxGroup: [0.26, 0.30]
    Combobox.Group: [0.26, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AccordionPanel](base-ui-react-accordionpanel.md) | @base-ui/react | React | 78.0 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Avatar.OnlineBadge](../rhodist-pilot-spark-web/spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 82.3 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Badge · antd](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label, appear only sometimes and show content. | Only Badge · antd has room for content in text. Not found in this one: what it is for. |
| [Badge · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label, appear only sometimes and show content. | Only Callout has a button in a note, room for content in a note and text in a note. Not found in this one: what it is for. |
| [CheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both can carry a label, appear only sometimes and show content. | Only CheckboxGroup has room for content in a group. Not found in this one: what it is for. |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both can carry a label, appear only sometimes and show content. | Only Combobox.Group has room for content in a group. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
