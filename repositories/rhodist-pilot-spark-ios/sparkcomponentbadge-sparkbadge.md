---
name: SparkBadge
repository: rhodist-pilot/spark-ios
source: Modules/Components/Badge/Sources/Core/View/SparkBadge.swift
framework: SwiftUI
written or installed: written
owner: none
score: 80.55
findings:
  - accessibility tests
  - composed content
  - edge case coverage
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
  - text overflow handling
  - usage examples
very similar components: none
component version: 2.5.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SparkBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SparkBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkBadge"]{1.0000, 0.9200, 0.7750, 0.5000, 1.0000, 1.0000, 1.0000, 0.0000, 0.6000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._
- **Input documentation.** Undocumented inputs: unit, value. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title SparkBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SparkBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    SandpackCodeEditor · codesandbox/sandpack-react: [0.31, 0.30]
    SandpackCodeEditor · codesandbox/sandpack-react: [0.31, 0.30]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.31, 0.23]
    SandpackCodeViewer · codesandbox/sandpack-react: [0.31, 0.23]
    PriceTag: [0.28, 0.36]
    ScrollNumber: [0.28, 0.41]
    Loading: [0.27, 0.40]
    Spin: [0.27, 0.30]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can carry a label and appear only sometimes. | Only this one has text. Not found in this one: what it is for. |
| [SandpackCodeEditor · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeeditor.md) | @codesandbox/sandpack-react | React | 68.3 | Both can carry a label and appear only sometimes. | Only this one has text. Not found in this one: what it is for. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can carry a label and appear only sometimes. | Only this one has text. Not found in this one: what it is for. |
| [SandpackCodeViewer · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackcodeviewer.md) | @codesandbox/sandpack-react | React | 64.5 | Both can carry a label and appear only sometimes. | Only this one has text. Not found in this one: what it is for. |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can carry a label and appear only sometimes, and have text. | Only PriceTag has text that can show content. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can carry a label and appear only sometimes, and have text. | Only ScrollNumber has text that can show content. Not found in this one: what it is for. |
| [Loading](../rhodist-pilot-naive-ui/naive-ui-loading.md) | naive-ui | Vue | 74.4 | Both can carry a label and appear only sometimes. | Only this one has text. Only Loading has an icon that can draw a picture, and has an icon in an image and room for content in an image. Not found in this one: what it is for. |
| [Spin](../rhodist-pilot-naive-ui/naive-ui-spin.md) | naive-ui | Vue | 68.8 | Both can carry a label and appear only sometimes. | Only this one has text. Only Spin has an icon that can draw a picture, and has an icon in an image and room for content in an image. Not found in either: what it is for. |
