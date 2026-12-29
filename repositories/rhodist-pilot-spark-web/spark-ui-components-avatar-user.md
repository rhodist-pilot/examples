---
name: Avatar.User
repository: rhodist-pilot/spark-web
source: packages/components/src/avatar/AvatarUser.tsx
framework: React
written or installed: written
owner: none
score: 80.25
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Avatar.User

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar.User
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Avatar.User"]{1.0000, 1.0000, 0.6667, 0.5625, 0.7400, 0.1667, 1.0000, 0.8819, 1.0000, 0.3333, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild, children, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Avatar.User"] --> u0["A11yAvatar"]
```

**Components built on Avatar.User**

- [A11yAvatar](spark-a11yavatar.md)

## Similarity

```mermaid
quadrantChart
    title Avatar.User
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar.User: [0.93, 0.50] radius: 8, color: #1a7f37
    BadgeGroup: [0.20, 0.47]
    BadgeItem: [0.20, 0.46]
    Breadcrumb · naive-ui: [0.20, 0.43]
    Breadcrumb · spark-ui/components: [0.20, 0.47]
    CheckboxGroup: [0.20, 0.51]
    ChipGroup: [0.20, 0.60]
    Dropdown.Group: [0.20, 0.49]
    MenuFilterGroup: [0.20, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BadgeGroup](../rhodist-pilot-known-components/fixture-feature-react-wrapper-badgegroup.md) | @fixture/feature-react-wrapper | React | 78.5 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [BadgeItem](spark-ui-components-badgeitem.md) | @spark-ui/components | React | 78.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both can carry a label and show content. | Only Breadcrumb · naive-ui has a list in a navigation. Not found in this one: what it is for. |
| [Breadcrumb · @spark-ui/components](spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 78.2 | Both can carry a label and show content. | Only Breadcrumb · @spark-ui/components has a list in a navigation. Not found in this one: what it is for. |
| [CheckboxGroup](../mui-base-ui/base-ui-react-checkboxgroup.md) | @base-ui/react | React | 81.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [ChipGroup](../rhodist-pilot-known-components/fixture-feature-vue-indirection-chipgroup.md) | @fixture/feature-vue-indirection | Vue | 86.3 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | @spark-ui/components | React | 79.8 | Both can carry a label and show content. | Not found in this one: what it is for. |
| [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md) | @base-ui/react | React | 79.0 | Both can carry a label and show content. | Not found in this one: what it is for. |
