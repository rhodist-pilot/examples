---
name: BadgeItem
repository: rhodist-pilot/spark-web
source: packages/components/src/badge/BadgeItem.tsx
framework: React
written or installed: written
owner: none
score: 78.02
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - small dependency tree
  - translatable text
  - tree shakability
  - visual regression baseline
very similar components:
  - Avatar.OnlineBadge
  - Badge
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# BadgeItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BadgeItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["BadgeItem"]{0.8000, 1.0000, 0.9167, 0.6875, 0.7400, 0.1667, 1.0000, 0.8819, 0.0000, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 4 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, intent, size, className. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["BadgeItem"] --> u0["Badge"]
```

**Components built on BadgeItem**

- [Badge](spark-ui-components-badge.md)

## Similarity

```mermaid
quadrantChart
    title BadgeItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BadgeItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.OnlineBadge: [0.81, 0.56]
    Badge: [0.79, 0.52]
    Toast: [0.47, 0.49]
    ComboboxEmpty: [0.43, 0.64]
    ComboboxStatus: [0.43, 0.64]
    FilterDropdownEmpty: [0.43, 0.36]
    MenuEmpty: [0.43, 0.64]
    SliderValue: [0.43, 0.58]
```

The most similar is Avatar.OnlineBadge. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar.OnlineBadge](spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 81.5 | Both are statuses. Both have a status that can carry a label and show content. | Only Avatar.OnlineBadge can appear only sometimes. |
| [Badge](spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both are statuses. Both have a status that can carry a label and show content. | Only Badge can appear only sometimes, and has room for content. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only Toast has room for content in a status. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only ComboboxEmpty has a status that can announce changes. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only ComboboxStatus has a status that can announce changes. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 69.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only FilterDropdownEmpty has a status that can announce changes. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only MenuEmpty has a status that can announce changes. |
| [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) | @base-ui/react | React | 83.1 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only SliderValue has a status that can announce changes. |
