---
name: SparkUISegmentedGauge
repository: rhodist-pilot/spark-ios
source: Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift
framework: UIKit
written or installed: written
owner: none
score: 89.81
findings:
  - edge case coverage
  - few inputs
  - input defaults
  - null tolerance
  - simple functions
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SparkUISegmentedGauge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkUISegmentedGauge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUISegmentedGauge"]{1.0000, 0.8509, 0.7857, 0.8000, 1.0000, 0.9875, 1.0000, 1.0000, 0.4545, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkAdaptiveUIStackView"] --> c["SparkUISegmentedGauge"]
```

## Similarity

```mermaid
quadrantChart
    title SparkUISegmentedGauge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkUISegmentedGauge: [0.93, 0.50] radius: 8, color: #1a7f37
    Indent: [0.40, 0.15]
    SparkUIBadge: [0.40, 0.45]
    SparkUIDivider: [0.40, 0.36]
    CartBadge: [0.38, 0.09]
    FocusScope: [0.33, 0.45]
    ComboboxIcon: [0.32, 0.40]
    ItemIndicator: [0.32, 0.36]
    MenuCheckboxItemIndicator: [0.32, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Indent](../react-component-tree/rc-component-tree-indent.md) | @rc-component/tree | React | 69.0 | Both have text that can be hidden. | Only this one can carry a label. Not found in this one: what it is for. Not found in Indent: what it is for and what it is made of. |
| [SparkUIBadge](spark-sparkuibadge.md) | Spark | UIKit | 86.6 | Both have text that can be hidden. | Only this one can carry a label. Not found in either: what it is for. |
| [SparkUIDivider](spark-sparkuidivider.md) | Spark | UIKit | 81.3 | Both have text that can be hidden. | Only this one can carry a label. Not found in either: what it is for. |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both can carry a label, and have text that can be hidden. | Only CartBadge can appear only sometimes, has text that can show content, and has room for content in text. Not found in this one: what it is for. |
| [FocusScope](../adobe-react-spectrum/react-aria-focus-focusscope.md) | @react-aria/focus | React | 87.0 | Both have text that can be hidden. | Only this one can carry a label, and has text. Only FocusScope can show content. Not found in either: what it is for. |
| [ComboboxIcon](../mui-base-ui/base-ui-react-comboboxicon.md) | @base-ui/react | React | 83.7 | Both have text that can be hidden. | Only this one can carry a label. Only ComboboxIcon has text that can show content. Not found in this one: what it is for. Not found in ComboboxIcon: what it is for and what it is made of. |
| [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md) | @base-ui/react | React | 81.2 | Both have text that can be hidden. | Only this one can carry a label. Only ItemIndicator has text that can show content. Not found in this one: what it is for. Not found in ItemIndicator: what it is for and what it is made of. |
| [MenuCheckboxItemIndicator](../mui-base-ui/base-ui-react-menucheckboxitemindicator.md) | @base-ui/react | React | 85.9 | Both have text that can be hidden. | Only this one can carry a label. Only MenuCheckboxItemIndicator has text that can show content. Not found in this one: what it is for. Not found in MenuCheckboxItemIndicator: what it is for and what it is made of. |
