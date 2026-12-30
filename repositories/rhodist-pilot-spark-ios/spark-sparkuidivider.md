---
name: SparkUIDivider
repository: rhodist-pilot/spark-ios
source: Modules/Components/Divider/Sources/Core/View/UIKit/SparkUIDivider.swift
framework: UIKit
written or installed: written
owner: none
score: 81.3
findings:
  - accessibility tests
  - edge case coverage
  - input defaults
  - null tolerance
  - style overrides
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkUIDivider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUIDivider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIDivider"]{1.0000, 0.8000, 0.7857, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DividerSeparatorUIView"] --> c["SparkUIDivider"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUIDivider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUIDivider: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIBadge: [0.61, 0.59]
    Indent: [0.59, 0.30]
    FocusScope: [0.48, 0.59]
    CssVarsDetailsMobile: [0.45, 0.22]
    EllipsisMeasure: [0.45, 0.10]
    InputOTP.Slot: [0.45, 0.43]
    WaNumberTicker: [0.45, 0.41]
    ComboboxIcon: [0.44, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SparkUIBadge](spark-sparkuibadge.md) | Spark | UIKit | 86.6 | Both have text that can be hidden. | Not found in either: what it is for. |
| [Indent](../react-component-tree/rc-component-tree-indent.md) | @rc-component/tree | React | 69.0 | Both have text that can be hidden. | Not found in this one: what it is for. Not found in Indent: what it is for and what it is made of. |
| [FocusScope](../adobe-react-spectrum/react-aria-focus-focusscope.md) | @react-aria/focus | React | 87.0 | Both have text that can be hidden. | Only this one has text. Only FocusScope can show content, and has room for content. Not found in either: what it is for. |
| [CssVarsDetailsMobile](../rhodist-pilot-bits-ui/docs-cssvarsdetailsmobile.md) | docs | Svelte | 64.3 | Both have text that can be hidden. | Only CssVarsDetailsMobile can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [EllipsisMeasure](../rhodist-pilot-ant-design/antd-ellipsismeasure.md) | antd | React | 57.4 | Both have text that can be hidden. | Only EllipsisMeasure can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [InputOTP.Slot](../rhodist-pilot-spark-web/spark-ui-components-inputotp-slot.md) | @spark-ui/components | React | 77.2 | Both have text that can be hidden. | Only InputOTP.Slot can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [WaNumberTicker](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberticker.md) | @awesome.me/webawesome | Lit | 75.8 | Both have text that can be hidden. | Only WaNumberTicker can appear only sometimes, and has text that can show content. Not found in this one: what it is for. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 84.6 | Both have text that can be hidden. | Only ComboboxIcon has text that can show content. Not found in this one: what it is for. Not found in ComboboxIcon: what it is for and what it is made of. |
