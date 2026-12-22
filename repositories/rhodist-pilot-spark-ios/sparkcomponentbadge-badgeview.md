---
name: BadgeView
repository: rhodist-pilot/spark-ios
source: Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 85.42
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - style overrides
  - translatable text
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# BadgeView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BadgeView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["BadgeView"]{1.0000, 1.0000, 0.7857, 0.5000, 1.0000, 1.0000, 1.0000, 0.3333, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title BadgeView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BadgeView: [0.93, 0.50] radius: 8, color: #1a7f37
    DatePickerTitle: [0.52, 0.36]
    DateRangePickerTitle: [0.52, 0.37]
    SwitcherIconCom: [0.52, 0.08]
    RadioGroup.Radio: [0.47, 0.46]
    AvatarFallback: [0.40, 0.28]
    BitsConfigDirectionTest: [0.40, 0.25]
    CheckboxIndicator: [0.40, 0.49]
    RadioIndicator: [0.40, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DatePickerTitle](../compose-material3/material3-datepickertitle.md) | material3 | Jetpack Compose | 77.3 | Both are text. Both can appear only sometimes, and have text. | — |
| [DateRangePickerTitle](../compose-material3/material3-daterangepickertitle.md) | material3 | Jetpack Compose | 77.6 | Both are text. Both can appear only sometimes, and have text. | — |
| [SwitcherIconCom](../rhodist-pilot-ant-design/antd-switchericoncom.md) | antd | React | 60.0 | Both are text. Both can appear only sometimes, and have text. | — |
| [RadioGroup.Radio](../rhodist-pilot-spark-web/spark-ui-components-radiogroup-radio.md) | @spark-ui/components | React | 83.3 | Both are text. Both can appear only sometimes, and have text. | Only RadioGroup.Radio can show content, and has room for content in text. |
| [AvatarFallback](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarfallback.md) | @radix-ui/react-avatar | React | 72.5 | Both are text. Both can appear only sometimes, and have text. | Only AvatarFallback has text that can show content. |
| [BitsConfigDirectionTest](../rhodist-pilot-bits-ui/tests-bitsconfigdirectiontest.md) | tests | Svelte | 70.3 | Both are text. Both can appear only sometimes, and have text. | Only BitsConfigDirectionTest has text that can show content. |
| [CheckboxIndicator](../mui-base-ui/base-ui-react-checkboxindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text. | Only CheckboxIndicator has text that can show content. |
| [RadioIndicator](../mui-base-ui/base-ui-react-radioindicator.md) | @base-ui/react | React | 84.9 | Both are text. Both can appear only sometimes, and have text. | Only RadioIndicator has text that can show content. |
