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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. 1 found. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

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
