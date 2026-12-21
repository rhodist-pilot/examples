---
name: ComboboxGroup
repository: mui/base-ui
source: combobox/group/ComboboxGroup.mjs
framework: React
written or installed: installed
author: MUI Team
score: 77.99
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - semantic elements
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ComboboxGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ComboboxGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ComboboxGroup"]{0.5000, 1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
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
    Accordion.ItemContent: [0.26, 0.52]
    AccordionPanel: [0.26, 0.50]
    Avatar.OnlineBadge: [0.26, 0.56]
    Badge · antd: [0.26, 0.52]
    Badge · spark-ui/components: [0.26, 0.52]
    Callout: [0.26, 0.68]
    CheckboxGroup: [0.26, 0.32]
    Combobox.Group: [0.26, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AccordionPanel](base-ui-react-accordionpanel.md) | @base-ui/react | React | 78.0 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Avatar.OnlineBadge](../rhodist-pilot-spark-web/spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 81.5 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Badge · antd](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label, appear only sometimes and show content. | Only Badge · antd has room for content in text. Not found in this one: what it is for. |
| [Badge · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label, appear only sometimes and show content. | Only Callout has a button in a note, room for content in a note and text in a note. Not found in this one: what it is for. |
| [CheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both can carry a label, appear only sometimes and show content. | Only CheckboxGroup has room for content in a group. Not found in this one: what it is for. |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both can carry a label, appear only sometimes and show content. | Only Combobox.Group has room for content in a group. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
