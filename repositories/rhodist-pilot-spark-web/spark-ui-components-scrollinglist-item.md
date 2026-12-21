---
name: ScrollingList.Item
repository: rhodist-pilot/spark-web
source: packages/components/src/scrolling-list/ScrollingListItem.tsx
framework: React
written or installed: written
owner: none
score: 84.91
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Li · docs
  - Li · naive-ui
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollingList.Item

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollingList.Item
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ScrollingList.Item"]{1.0000, 1.0000, 0.8333, 0.6875, 0.7000, 0.1667, 1.0000, 0.8819, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, className. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ScrollingList.Item
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollingList.Item: [0.93, 0.50] radius: 8, color: #1a7f37
    Li · docs: [0.76, 0.03]
    Li · naive-ui: [0.76, 0.29]
    Breadcrumb.Item · spark-ui/components: [0.71, 0.34]
    NavigationMenuItem · base-ui/react: [0.71, 0.42]
    NavigationMenuItem · bits-ui: [0.68, 0.23]
    NavigationMenuItem · radix-ui/react-navigation-menu: [0.56, 0.19]
    Breadcrumb.Item · antd: [0.53, 0.33]
    InternalBreadcrumbItem: [0.53, 0.34]
```

The most similar is Li · docs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | — |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | — |
| [Breadcrumb.Item · @spark-ui/components](spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 75.4 | Both are list items. Both have a list item that can show content. | Only this one has room for content in a list item. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 80.3 | Both are list items. Both have a list item that can show content. | Only this one has room for content in a list item. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only NavigationMenuItem · bits-ui can appear only sometimes, and has room for content. |
| [NavigationMenuItem · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.0 | Both are list items. Both have a list item that can show content. | Only this one has room for content in a list item. Only NavigationMenuItem · @radix-ui/react-navigation-menu can appear elsewhere on the page. |
| [Breadcrumb.Item · antd](../rhodist-pilot-ant-design/antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only Breadcrumb.Item · antd can appear only sometimes, has text that can show content, and has text in a list item. |
| [InternalBreadcrumbItem](../rhodist-pilot-ant-design/antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only InternalBreadcrumbItem can appear only sometimes, has text that can show content, and has text in a list item. |
