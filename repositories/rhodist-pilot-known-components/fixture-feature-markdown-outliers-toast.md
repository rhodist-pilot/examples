---
name: Toast
repository: rhodist-pilot/known-components
source: feature-markdown-outliers/src/Toast/Toast.tsx
framework: React
written or installed: written
owner: none
score: 77.54
findings:
  - edge case coverage
  - element access
  - interaction tests
  - labels from page
  - null tolerance
  - semantic elements
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Toast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toast"]{0.5000, 1.0000, 0.8333, 0.8125, 0.5385, 1.0000, 1.0000, 1.0000, 1.0000, 0.3333, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Usage examples.** The documentation has only 1 usage example. Add examples of common uses. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toast: [0.93, 0.50] radius: 8, color: #1a7f37
    WaBadge: [0.62, 0.47]
    BadgeItem: [0.47, 0.51]
    Avatar.OnlineBadge: [0.45, 0.58]
    Badge: [0.44, 0.52]
    ComboboxEmpty: [0.44, 0.65]
    ComboboxStatus: [0.44, 0.65]
    FilterDropdownEmpty: [0.44, 0.38]
    MenuEmpty: [0.44, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaBadge](../rhodist-pilot-webawesome/awesome-me-webawesome-wabadge.md) | @awesome.me/webawesome | Lit | 75.9 | Both are statuses. Both have a status that can show content, and have room for content in a status. | Only WaBadge has text that can show content, and has room for content in text. |
| [BadgeItem](../rhodist-pilot-spark-web/spark-ui-components-badgeitem.md) | @spark-ui/components | React | 78.0 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only BadgeItem has a status that can carry a label. |
| [Avatar.OnlineBadge](../rhodist-pilot-spark-web/spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 82.3 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only Avatar.OnlineBadge can appear only sometimes, and has a status that can carry a label. |
| [Badge](../rhodist-pilot-spark-web/spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only Badge can appear only sometimes, has a status that can carry a label, and has room for content. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only ComboboxEmpty has a status that can announce changes. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only ComboboxStatus has a status that can announce changes. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 70.5 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only FilterDropdownEmpty has a status that can announce changes. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has room for content in a status. Only MenuEmpty has a status that can announce changes. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
