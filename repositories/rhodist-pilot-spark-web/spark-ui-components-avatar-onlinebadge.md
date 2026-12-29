---
name: Avatar.OnlineBadge
repository: rhodist-pilot/spark-web
source: packages/components/src/avatar/AvatarOnlineBadge.tsx
framework: React
written or installed: written
owner: none
score: 82.27
findings:
  - component description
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
rhodist version: source-104857db1256
---

# Avatar.OnlineBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar.OnlineBadge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar.OnlineBadge"]{0.8000, 1.0000, 0.8000, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: angle. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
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
    Badge: [0.83, 0.44]
    BadgeItem: [0.81, 0.43]
    Toast: [0.45, 0.42]
    Banner: [0.42, 0.52]
    ComboboxEmpty: [0.42, 0.57]
    ComboboxStatus: [0.42, 0.57]
    FilterDropdownEmpty: [0.42, 0.30]
    MenuEmpty: [0.42, 0.57]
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
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 70.5 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only FilterDropdownEmpty has a status that can announce changes. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one can appear only sometimes, and has a status that can carry a label. Only MenuEmpty has a status that can announce changes. |
