---
name: Badge
repository: rhodist-pilot/ant-design
source: components/badge/Badge.tsx
framework: React
written or installed: written
owner: none
score: 79.12
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
very similar components:
  - PriceTag
  - ScrollNumber
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Badge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Badge"]{1.0000, 0.6857, 0.7292, 0.5800, 0.5000, 0.7500, 1.0000, 1.0000, 0.4444, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 83.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 308.5 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: count (slot), text (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: style, prefixCls, scrollNumberPrefixCls, className, rootClassName, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 43 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["Badge"]
  p1["ScrollNumber"] --> c
  c --> u0["FloatButton"]
```

**Components built on Badge**

- [FloatButton](antd-floatbutton.md)

## Similarity

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.79, 0.39]
    ScrollNumber: [0.79, 0.43]
    CartBadge: [0.60, 0.27]
    Checkbox: [0.50, 0.53]
    Code: [0.50, 0.32]
    Dropdown.Value: [0.50, 0.50]
    TableHeaderSelectionCheckbox: [0.50, 0.25]
    TableSelectionCheckbox: [0.50, 0.30]
```

The most similar is PriceTag. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has room for content in text. |
| [ScrollNumber](antd-scrollnumber.md) | antd | React | 75.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only this one has room for content in text. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both are text. Both can appear only sometimes, have text that can carry a label and show content, and have room for content in text. | Only CartBadge has text that can be hidden. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a label. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a label. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a label. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a label. |
| [TableSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
