---
name: FormFieldView
repository: rhodist-pilot/spark-ios
source: Modules/Components/FormField/Sources/Core/View/SwiftUI/FormFieldView.swift
framework: SwiftUI
written or installed: written
owner: none
score: 85.04
findings:
  - accessibility tests
  - boolean input hygiene
  - edge case coverage
  - few inputs
  - input naming
  - simple functions
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FormFieldView

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FormFieldView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FormFieldView"]{1.0000, 1.0000, 0.6857, 0.7857, 0.5000, 1.0000, 0.9875, 1.0000, 0.5000, 1.0000, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isRequired / isTitleRequired. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: component (slot), helperImage (slot). _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SparkAdaptiveStack"] --> c["FormFieldView"]
  p1["SparkOptionalHStack"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FormFieldView
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FormFieldView: [0.93, 0.50] radius: 8, color: #1a7f37
    CartBadge: [0.22, 0.17]
    ComboboxPopup: [0.20, 0.24]
    Circle: [0.19, 0.25]
    PriceTag: [0.19, 0.29]
    ScrollNumber: [0.19, 0.33]
    Close: [0.19, 0.31]
    RadioButtonGroupView: [0.18, 0.24]
    RadioButtonView: [0.18, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CartBadge](../rhodist-pilot-acme-storefront/acme-storefront-cartbadge.md) | @acme/storefront | Vue | 65.1 | Both can be hidden and appear only sometimes, and have text that can carry a label. | Only this one can react to focus, and has text that can describe its value in words. Only CartBadge has text that can be hidden and show content, and has room for content in text. Not found in this one: what it is for. |
| [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) | @base-ui/react | React | 69.2 | Both can react to focus and appear only sometimes, and have text that can carry a label. | Only this one can be hidden, and has text that can describe its value in words. Only ComboboxPopup has text that can take focus, be pressed and show content. Not found in either: what it is for. |
| [Circle](../rhodist-pilot-naive-ui/naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both can be hidden and appear only sometimes, and have text that can carry a label. | Only this one can react to focus, and has text that can describe its value in words. Only Circle has text that can be disabled, be pressed and be hidden. Not found in either: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can appear only sometimes, and have text that can carry a label. | Only this one can react to focus and be hidden, and has text that can describe its value in words. Only PriceTag has text that can show content. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can appear only sometimes, and have text that can carry a label. | Only this one can react to focus and be hidden, and has text that can describe its value in words. Only ScrollNumber has text that can show content. Not found in this one: what it is for. |
| [Close](../rhodist-pilot-naive-ui/naive-ui-close.md) | naive-ui | Vue | 73.5 | Both can be hidden, and have text that can carry a label. | Only this one can react to focus and appear only sometimes, and has text that can describe its value in words. Only Close has text that can be disabled, be pressed and be hidden. Not found in either: what it is for. |
| [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) | SparkComponentRadioButton | SwiftUI | 69.3 | Both can describe its value in words, carry a label and appear only sometimes. | Only this one can react to focus and be hidden, and has text. Only RadioButtonGroupView can be selected. Not found in either: what it is for. |
| [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) | SparkComponentRadioButton | SwiftUI | 84.0 | Both can describe its value in words, carry a label and appear only sometimes. | Only this one can react to focus and be hidden. Only RadioButtonView can be selected. Not found in either: what it is for. |
