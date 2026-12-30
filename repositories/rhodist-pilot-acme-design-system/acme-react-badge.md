---
name: Badge
repository: rhodist-pilot/acme-design-system
source: src/Badge/Badge.tsx
framework: React
written or installed: written
owner: none
score: 51.84
findings:
  - border tokens
  - color tokens
  - component description
  - edge case coverage
  - element access
  - few hardcoded values
  - input documentation
  - spacing tokens
  - state coverage
  - style overrides
  - test existence
  - text overflow handling
  - theme compatibility
  - typography tokens
  - usage examples
  - usage guidance
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Badge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Badge"]{0.0600, 0.8333, 0.0714, 0.0000, 1.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Design Token Compliance

- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 13 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, tone. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · fixture/feature-react-wrapper: [0.68, 0.97]
    Chip.Content: [0.68, 0.93]
    Chip.LeadingIcon: [0.68, 0.89]
    Chip.TrailingIcon: [0.68, 0.89]
    ChipIcon: [0.68, 0.93]
    Combobox.ItemText: [0.68, 0.94]
    Dropdown.ItemText: [0.68, 0.91]
    IconWrapper: [0.68, 0.95]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @fixture/feature-react-wrapper](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badge.md) | @fixture/feature-react-wrapper | React | 85.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.Content](../rhodist-pilot-spark-web/spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.TrailingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [ChipIcon](../rhodist-pilot-spark-web/spark-ui-components-chipicon.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Combobox.ItemText](../rhodist-pilot-spark-web/spark-ui-components-combobox-itemtext.md) | @spark-ui/components | React | 78.0 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Dropdown.ItemText](../rhodist-pilot-spark-web/spark-ui-components-dropdown-itemtext.md) | @spark-ui/components | React | 76.1 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [IconWrapper](../rhodist-pilot-ant-design/antd-iconwrapper.md) | antd | React | 78.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
