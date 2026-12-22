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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Security

- **Raw markup.** Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 8 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._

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
