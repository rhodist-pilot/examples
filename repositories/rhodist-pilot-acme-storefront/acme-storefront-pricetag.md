---
name: PriceTag
repository: rhodist-pilot/acme-storefront
source: src/components/PriceTag.vue
framework: Vue
written or installed: written
owner: none
score: 50.83
findings:
  - accessibility tests
  - changelog
  - color tokens
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - input defaults
  - input documentation
  - locale aware formatting
  - null tolerance
  - spacing tokens
  - state coverage
  - text overflow handling
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PriceTag"]{0.1029, 0.8000, 0.0000, 0.4000, 1.0000, 1.0000, 1.0000, 0.5000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: amount, compareAt. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Design Token Compliance

- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (7 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["PriceTag"] --> u0["ProductCard"]
```

**Components built on PriceTag**

- [ProductCard](acme-storefront-productcard.md)

## Similarity

```mermaid
quadrantChart
    title PriceTag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    PriceTag: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleNumber: [0.72, 0.92]
    SlotMachineNumber: [0.72, 0.77]
    StatisticNumber: [0.72, 0.91]
    Checkbox: [0.69, 0.97]
    Code: [0.69, 0.79]
    Dropdown.Value: [0.69, 0.97]
    TableHeaderSelectionCheckbox: [0.69, 0.73]
    TableSelectionCheckbox: [0.69, 0.77]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SingleNumber](../rhodist-pilot-ant-design/antd-singlenumber.md) | antd | React | 75.9 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [SlotMachineNumber](../rhodist-pilot-naive-ui/naive-ui-slotmachinenumber.md) | naive-ui | Vue | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [StatisticNumber](../rhodist-pilot-ant-design/antd-statisticnumber.md) | antd | React | 75.6 | Both are text. Both can appear only sometimes, and have text that can show content. | — |
| [Checkbox](../rhodist-pilot-spark-web/spark-ui-components-checkbox.md) | @spark-ui/components | React | 81.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Checkbox has room for content in text. |
| [Code](../rhodist-pilot-naive-ui/naive-ui-code.md) | naive-ui | Vue | 68.1 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Code has room for content in text. |
| [Dropdown.Value](../rhodist-pilot-spark-web/spark-ui-components-dropdown-value.md) | @spark-ui/components | React | 79.3 | Both are text. Both can appear only sometimes, and have text that can show content. | Only Dropdown.Value has room for content in text. |
| [TableHeaderSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) | @spark-ui/components | React | 64.4 | Both are text. Both can appear only sometimes, and have text that can show content. | Only TableHeaderSelectionCheckbox has room for content in text. |
| [TableSelectionCheckbox](../rhodist-pilot-spark-web/spark-ui-components-tableselectioncheckbox.md) | @spark-ui/components | React | 67.2 | Both are text. Both can appear only sometimes, and have text that can show content. | Only TableSelectionCheckbox has room for content in text. |
