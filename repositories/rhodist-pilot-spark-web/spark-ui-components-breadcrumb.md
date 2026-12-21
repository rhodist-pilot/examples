---
name: Breadcrumb
repository: rhodist-pilot/spark-web
source: packages/components/src/breadcrumb/Breadcrumb.tsx
framework: React
written or installed: written
owner: none
score: 77.36
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# Breadcrumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Breadcrumb"]{1.0000, 1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 0.9167, 0.8819, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, aria-label, ref. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    Breadcrumb · naive-ui: [0.82, 0.48]
    Pagination: [0.48, 0.58]
    ProgressTracker: [0.48, 0.64]
    NavigationMenu · bits-ui: [0.45, 0.42]
    NavigationMenu · radix-ui/react-navigation-menu: [0.44, 0.49]
    WaStepper: [0.41, 0.48]
    WaBreadcrumb: [0.38, 0.43]
    Breadcrumb · antd: [0.34, 0.54]
```

The most similar is Breadcrumb · naive-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only Breadcrumb · naive-ui has room for content in a list. |
| [Pagination](spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a navigation that can carry a label. Only Pagination has room for content in a list. |
| [ProgressTracker](spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a navigation that can carry a label. Only ProgressTracker has room for content in a list. |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation. Only NavigationMenu · bits-ui can appear only sometimes, has a navigation that can show content, and has room for content in a navigation. |
| [NavigationMenu · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 76.9 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation. Only NavigationMenu · @radix-ui/react-navigation-menu can appear elsewhere on the page, and has a navigation that can show content. |
| [WaStepper](../rhodist-pilot-webawesome/awesome-me-webawesome-wastepper.md) | @awesome.me/webawesome | Lit | 75.9 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only WaStepper has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation. Only WaBreadcrumb has a navigation that can show content, and has text that can be hidden and show content. |
| [Breadcrumb · antd](../rhodist-pilot-ant-design/antd-breadcrumb.md) | antd | React | 79.8 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a navigation that can carry a label. Only Breadcrumb · antd has a list item that can show content, has text that can show content, and has room for content in a list. |
