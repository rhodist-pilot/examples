---
name: Breadcrumb
repository: rhodist-pilot/spark-web
source: packages/components/src/breadcrumb/Breadcrumb.tsx
framework: React
written or installed: written
owner: none
score: 78.17
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Breadcrumb · naive-ui
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Breadcrumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Breadcrumb"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, aria-label, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Breadcrumb"] --> u0["A11yBreadcrumb"]
  c --> u1["ComponentDecisionGuide"]
```

**Components built on Breadcrumb**

- [A11yBreadcrumb](spark-a11ybreadcrumb.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)

## Similarity

```mermaid
quadrantChart
    title Breadcrumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb · naive-ui: [0.82, 0.46]
    Pagination: [0.48, 0.57]
    ProgressTracker: [0.48, 0.63]
    NavigationMenu · bits-ui: [0.45, 0.40]
    NavigationMenu · radix-ui/react-navigation-menu: [0.44, 0.50]
    WaStepper: [0.41, 0.46]
    WaBreadcrumb: [0.38, 0.41]
    Breadcrumb · antd: [0.34, 0.53]
```

The most similar is Breadcrumb · naive-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only Breadcrumb · naive-ui has room for content in a list. |
| [Pagination](spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a navigation that can carry a label. Only Pagination has room for content in a list. |
| [ProgressTracker](spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a navigation that can carry a label. Only ProgressTracker has room for content in a list. |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation. Only NavigationMenu · bits-ui can appear only sometimes, has a navigation that can show content, and has room for content in a navigation. |
| [NavigationMenu · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation. Only NavigationMenu · @radix-ui/react-navigation-menu can appear elsewhere on the page, and has a navigation that can show content. |
| [WaStepper](../rhodist-pilot-webawesome/awesome-me-webawesome-wastepper.md) | @awesome.me/webawesome | Lit | 75.9 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only WaStepper has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation. Only WaBreadcrumb has a navigation that can show content, and has text that can be hidden and show content. |
| [Breadcrumb · antd](../rhodist-pilot-ant-design/antd-breadcrumb.md) | antd | React | 79.8 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a navigation that can carry a label. Only Breadcrumb · antd has a list item that can show content, has text that can show content, and has room for content in a list. |
