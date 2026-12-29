---
name: Badge
repository: rhodist-pilot/known-components
source: feature-react-wrapper/src/Badge/Badge.tsx
framework: React
written or installed: written
owner: none
score: 85.81
findings:
  - accessibility tests
  - edge case coverage
  - element access
  - input defaults
  - null tolerance
  - visual regression baseline
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Badge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Badge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Badge"]{1.0000, 0.7778, 1.0000, 0.4000, 1.0000, 1.0000, 1.0000, 1.0000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Badge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Badge · fixture/feature-react-wrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge · acme/react: [0.68, 0.03]
    Chip.Content: [0.68, 0.36]
    Chip.LeadingIcon: [0.68, 0.33]
    Chip.TrailingIcon: [0.68, 0.33]
    ChipIcon: [0.68, 0.36]
    Combobox.ItemText: [0.68, 0.37]
    Dropdown.ItemText: [0.68, 0.34]
    IconWrapper: [0.68, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge · @acme/react](../rhodist-pilot-acme-design-system/acme-react-badge.md) | @acme/react | React | 51.8 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.Content](../rhodist-pilot-spark-web/spark-ui-components-chip-content.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-leadingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Chip.TrailingIcon](../rhodist-pilot-spark-web/spark-ui-components-chip-trailingicon.md) | @spark-ui/components | React | 75.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [ChipIcon](../rhodist-pilot-spark-web/spark-ui-components-chipicon.md) | @spark-ui/components | React | 77.4 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Combobox.ItemText](../rhodist-pilot-spark-web/spark-ui-components-combobox-itemtext.md) | @spark-ui/components | React | 78.0 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [Dropdown.ItemText](../rhodist-pilot-spark-web/spark-ui-components-dropdown-itemtext.md) | @spark-ui/components | React | 76.1 | Both are text. Both have text that can show content, and have room for content in text. | — |
| [IconWrapper](../rhodist-pilot-ant-design/antd-iconwrapper.md) | antd | React | 78.8 | Both are text. Both have text that can show content, and have room for content in text. | — |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
