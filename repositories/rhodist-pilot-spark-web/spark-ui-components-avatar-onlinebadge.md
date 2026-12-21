---
name: Avatar.OnlineBadge
repository: rhodist-pilot/spark-web
source: packages/components/src/avatar/AvatarOnlineBadge.tsx
framework: React
written or installed: written
owner: none
score: 81.46
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - semantic elements
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Badge
  - BadgeItem
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Avatar.OnlineBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar.OnlineBadge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar.OnlineBadge"]{0.8000, 1.0000, 0.8000, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: angle. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `AvatarOnlineBadge.tsx:36`: Using a spread operator here creates a new object unnecessarily.

### Impact

```mermaid
flowchart LR
  c["Avatar.OnlineBadge"] --> u0["A11yAvatar"]
```

**Components built on Avatar.OnlineBadge**

- [A11yAvatar](spark-a11yavatar.md)

## Similarity

```mermaid
quadrantChart
    title Avatar.OnlineBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar.OnlineBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    Badge: [0.83, 0.46]
    BadgeItem: [0.81, 0.44]
    Toast: [0.45, 0.43]
    Banner: [0.42, 0.53]
    ComboboxEmpty: [0.42, 0.59]
    ComboboxStatus: [0.42, 0.59]
    FilterDropdownEmpty: [0.42, 0.30]
    MenuEmpty: [0.42, 0.59]
```

The most similar is Badge. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Badge](spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both are statuses. Both can appear only sometimes, and have a status that can carry a label and show content. | Only Badge has room for content. |
| [BadgeItem](spark-ui-components-badgeitem.md) | @spark-ui/components | React | 78.0 | Both are statuses. Both have a status that can carry a label and show content. | Only this one can appear only sometimes. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only Toast has room for content in a status. |
| [Banner](../rhodist-pilot-known-components/fixture-feature-rhodist-ignore-banner.md) | @fixture/feature-rhodist-ignore | Vue | 83.5 | Both are statuses. Both can appear only sometimes and show content, and have a status that can carry a label. | Only this one has a status that can show content. Only Banner has a button that can carry a label and be pressed, and has text that can show content. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only ComboboxEmpty has a status that can announce changes. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only ComboboxStatus has a status that can announce changes. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 69.5 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only FilterDropdownEmpty has a status that can announce changes. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only MenuEmpty has a status that can announce changes. |
