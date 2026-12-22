---
name: PriceTag
repository: rhodist-pilot/known-components
source: installed-storefront/src/PriceTag/PriceTag.tsx
framework: React
written or installed: written
owner: none
score: 72.25
findings:
  - changelog
  - composed content
  - edge case coverage
  - element access
  - input defaults
  - null tolerance
  - state coverage
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components:
  - Badge
  - ScrollNumber
component version: 2.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# PriceTag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title PriceTag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PriceTag"]{1.0000, 1.0000, 0.6667, 0.5000, 0.0000, 0.6667, 1.0000, 1.0000, 1.0000, 0.3333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title PriceTag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PriceTag · fixture/installed-storefront: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollNumber: [0.82, 0.55]
    Badge: [0.79, 0.61]
    CartBadge: [0.56, 0.38]
    PriceTag · acme/storefront: [0.49, 0.14]
    SingleNumber: [0.49, 0.56]
    SlotMachineNumber: [0.49, 0.42]
    StatisticNumber: [0.49, 0.56]
    Checkbox: [0.46, 0.65]
```

The most similar is ScrollNumber. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | — |
| [Badge](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only Badge has room for content in text. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both are text. Both can appear only sometimes, and have text that can carry a label and show content. | Only CartBadge has text that can be hidden, and has room for content in text. |
| [PriceTag · @acme/storefront](../rhodist-pilot-acme-storefront/acme-storefront-pricetag.md) | @acme/storefront | Vue | 50.8 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only this one has text that can carry a label. Only Checkbox has room for content in text. |

## What could not be checked

- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
