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
rhodist version: source-104857db1256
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

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, intent, size, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    Avatar.OnlineBadge: [0.81, 0.57]
    Badge: [0.79, 0.52]
    Toast: [0.47, 0.49]
    ComboboxEmpty: [0.43, 0.64]
    ComboboxStatus: [0.43, 0.64]
    FilterDropdownEmpty: [0.43, 0.37]
    MenuEmpty: [0.43, 0.64]
    SliderValue: [0.43, 0.58]
```

The most similar is Avatar.OnlineBadge. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar.OnlineBadge](spark-ui-components-avatar-onlinebadge.md) | @spark-ui/components | React | 82.3 | Both are statuses. Both have a status that can carry a label and show content. | Only Avatar.OnlineBadge can appear only sometimes. |
| [Badge](spark-ui-components-badge.md) | @spark-ui/components | React | 78.9 | Both are statuses. Both have a status that can carry a label and show content. | Only Badge can appear only sometimes, and has room for content. |
| [Toast](../rhodist-pilot-known-components/fixture-feature-markdown-outliers-toast.md) | @fixture/feature-markdown-outliers | React | 77.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only Toast has room for content in a status. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only ComboboxEmpty has a status that can announce changes. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only ComboboxStatus has a status that can announce changes. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 70.5 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only FilterDropdownEmpty has a status that can announce changes. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only MenuEmpty has a status that can announce changes. |
| [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) | @base-ui/react | React | 83.1 | Both are statuses. Both have a status that can show content. | Only this one has a status that can carry a label. Only SliderValue has a status that can announce changes. |
