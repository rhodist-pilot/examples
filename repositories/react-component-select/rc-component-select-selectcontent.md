---
name: SelectContent
repository: react-component/select
source: es/SelectInput/Content/index.js
framework: React
written or installed: installed
owner: none
score: 77.37
findings:
  - component description
  - composed content
  - few runtime dependencies
  - style overrides
  - tree shakability
very similar components: none
component version: 1.12.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["SelectContent"]{1.0000, 1.0000, 0.0000, 0.5238, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 64.4 KB of code from outside its repository, mostly from @rc-component/util, @rc-component/overflow, react-is. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 16.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MultipleContent"] --> c["SelectContent"]
  p1["SingleContent"] --> c
  c --> u0["SelectInput"]
```

**Components built on SelectContent**

- [SelectInput](rc-component-select-selectinput.md)

## Similarity

```mermaid
quadrantChart
    title SelectContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion.ItemContent: [0.26, 0.53]
    AccordionPanel: [0.26, 0.51]
    Avatar.OnlineBadge: [0.26, 0.58]
    Badge · antd: [0.26, 0.53]
    Badge · spark-ui/components: [0.26, 0.53]
    Callout: [0.26, 0.69]
    CheckboxGroup: [0.26, 0.33]
    Combobox.Group: [0.26, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Accordion.ItemContent](../rhodist-pilot-spark-web/spark-ui-components-accordion-itemcontent.md) | @spark-ui/components | React | 79.3 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md) | @base-ui/react | React | 78.0 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Avatar.OnlineBadge](../rhodist-pilot-spark-web/spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 82.3 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Badge · antd](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Badge · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [CheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |
| [Combobox.Group](../rhodist-pilot-spark-web/spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both can carry a label, appear only sometimes and show content. | Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
