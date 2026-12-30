---
name: Breadcrumb.Item
repository: rhodist-pilot/spark-web
source: packages/components/src/breadcrumb/BreadcrumbItem.tsx
framework: React
written or installed: written
owner: none
score: 76.34
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - NavigationMenuItem
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Breadcrumb.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb.Item
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Breadcrumb.Item"]{1.0000, 0.8333, 0.5625, 0.7000, 0.1667, 1.0000, 0.8819, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Breadcrumb.Item"] --> u0["A11yBreadcrumb"]
  c --> u1["ComponentDecisionGuide"]
```

**Components built on Breadcrumb.Item**

- [A11yBreadcrumb](spark-a11ybreadcrumb.md)
- [ComponentDecisionGuide](spark-componentdecisionguide.md)

## Similarity

```mermaid
quadrantChart
    title Breadcrumb.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb.Item · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuItem · base-ui/react: [0.76, 0.58]
    Li · docs: [0.71, 0.15]
    Li · naive-ui: [0.71, 0.43]
    ScrollingList.Item: [0.71, 0.64]
    NavigationMenuItem · bits-ui: [0.64, 0.37]
    NavigationMenuItem · radix-ui/react-navigation-menu: [0.60, 0.34]
    Breadcrumb.Item · antd: [0.50, 0.48]
    InternalBreadcrumbItem: [0.50, 0.49]
```

The most similar is NavigationMenuItem · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both are list items. Both have a list item that can show content. | — |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content. | Only Li · docs has room for content in a list item. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both are list items. Both have a list item that can show content. | Only Li · naive-ui has room for content in a list item. |
| [ScrollingList.Item](spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both are list items. Both have a list item that can show content. | Only ScrollingList.Item has room for content in a list item. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both have a list item that can show content. | Only NavigationMenuItem · bits-ui can appear only sometimes, and has room for content in a list item and room for content. |
| [NavigationMenuItem · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both are list items. Both have a list item that can show content. | Only NavigationMenuItem · @radix-ui/react-navigation-menu can appear elsewhere on the page. |
| [Breadcrumb.Item · antd](../rhodist-pilot-ant-design/antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both have a list item that can show content. | Only Breadcrumb.Item · antd has text that can show content, and has room for content in a list item and text in a list item. |
| [InternalBreadcrumbItem](../rhodist-pilot-ant-design/antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both have a list item that can show content. | Only InternalBreadcrumbItem has text that can show content, and has room for content in a list item and text in a list item. |
