---
name: Tooltip
repository: rhodist-pilot/acme-design-system
source: src/Tooltip/Tooltip.tsx
framework: React
written or installed: written
owner: none
score: 73.72
findings:
  - component description
  - edge case coverage
  - element access
  - no raw markup
  - state coverage
  - style overrides
  - test existence
  - token resolution safety
  - usage examples
  - usage guidance
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tooltip

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tooltip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Tooltip"]{1.0000, 0.9286, 0.8000, 0.3571, 0.0000, 1.0000, 1.0000, 1.0000, 1.0000, 0.6250, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Security

- **Unsafe HTML.** The component displays HTML without cleaning it first, which could let an attacker add their own. Show plain text instead, or clean the HTML with a trusted sanitizer. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 8 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title Tooltip
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    Cell: [0.35, 0.34]
    Ellipsis: [0.35, 0.25]
    NPerformantEllipsis: [0.35, 0.44]
    Group: [0.27, 0.50]
    Checkbox: [0.27, 0.61]
    Divider.Content: [0.27, 0.61]
    RatingDisplay.Count: [0.27, 0.56]
    RatingDisplay.Value: [0.27, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Cell](../rhodist-pilot-naive-ui/naive-ui-cell.md) | naive-ui | Vue | 64.2 | Both are text. Both can appear only sometimes, have text that can react to hover and show content, and have room for content in text. | Only this one has text that can carry a description and react to focus, and has a tooltip that can show content. Only Cell can appear elsewhere on the page, and has text that can be pressed. |
| [Ellipsis](../rhodist-pilot-naive-ui/naive-ui-ellipsis.md) | naive-ui | Vue | 58.5 | Both are text. Both can appear only sometimes, have text that can react to hover and show content, and have room for content in text. | Only this one has text that can carry a description and react to focus, and has a tooltip that can show content. Only Ellipsis can appear elsewhere on the page, and has text that can be pressed. |
| [NPerformantEllipsis](../rhodist-pilot-naive-ui/naive-ui-nperformantellipsis.md) | naive-ui | Vue | 70.0 | Both are text. Both can appear only sometimes, have text that can react to hover and show content, and have room for content in text. | Only this one has text that can carry a description and react to focus, and has a tooltip that can show content. Only NPerformantEllipsis can appear elsewhere on the page, and has text that can be pressed. |
| [Group](../rhodist-pilot-ant-design/antd-components-radio-group-group.md) | antd | React | 73.6 | Both can react to focus and appear only sometimes, and have text that can react to hover and show content. | Only this one has text that can carry a description. Only Group has text that can carry a label and be pressed. Not found in Group: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can appear only sometimes, have text that can react to hover and show content, and have room for content in text. | Only this one has text that can carry a description and react to focus. Only Checkbox has text that can be pressed. Not found in Checkbox: what it is for. |
| [Divider.Content](../rhodist-pilot-spark-web/spark-ui-components-divider-content.md) | @spark-ui/components | React | 80.1 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a description and react to hover, and has a tooltip that can show content. |
| [RatingDisplay.Count](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-count.md) | @spark-ui/components | React | 77.5 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a description and react to hover, and has a tooltip that can show content. |
| [RatingDisplay.Value](../rhodist-pilot-spark-web/spark-ui-components-ratingdisplay-value.md) | @spark-ui/components | React | 79.8 | Both are text. Both can appear only sometimes, have text that can show content, and have room for content in text. | Only this one has text that can carry a description and react to hover, and has a tooltip that can show content. |
