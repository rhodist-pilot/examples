---
name: SparkUIBadge
repository: rhodist-pilot/spark-ios
source: Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift
framework: UIKit
written or installed: written
owner: none
score: 86.62
findings:
  - accessibility tests
  - edge case coverage
  - input defaults
  - null tolerance
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkUIBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIBadge"]{1.0000, 0.9000, 0.7857, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkUIBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIDivider: [0.61, 0.41]
    Indent: [0.59, 0.21]
    FocusScope: [0.48, 0.51]
    CssVarsDetailsMobile: [0.45, 0.13]
    EllipsisMeasure: [0.45, 0.03]
    InputOTP.Slot: [0.45, 0.29]
    WaNumberTicker: [0.45, 0.32]
    ComboboxIcon: [0.44, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUIDivider](spark-sparkuidivider.md) | Spark | UIKit | 81.3 | Both have text that can be hidden. | Not found in either: what it is for. |
| [Indent](../react-component-tree/rc-component-tree-indent.md) | @rc-component/tree | React | 69.0 | Both have text that can be hidden. | Not found in this one: what it is for. Not found in Indent: what it is for and what it is made of. |
| [FocusScope](../adobe-react-spectrum/react-aria-focus-focusscope.md) | @react-aria/focus | React | 87.0 | Both have text that can be hidden. | Only this one has text. Only FocusScope can show content, and has room for content. Not found in either: what it is for. |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both have text that can be hidden. | Only CssVarsDetailsMobile can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [EllipsisMeasure](../rhodist-pilot-ant-design/antd-ellipsismeasure.md) | antd | React | 57.4 | Both have text that can be hidden. | Only EllipsisMeasure can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 74.0 | Both have text that can be hidden. | Only InputOTP.Slot can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both have text that can be hidden. | Only WaNumberTicker can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden. | Only ComboboxIcon has text that can show content. Not found in this one: what it is for. Not found in ComboboxIcon: what it is for and what it is made of. |
