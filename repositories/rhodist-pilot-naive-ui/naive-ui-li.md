---
name: Li
repository: rhodist-pilot/naive-ui
source: src/typography/src/li.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.44
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Li · docs
  - ScrollingList.Item
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Li

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Li
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["Li"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title Li
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Li · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Li · docs: [0.76, 0.22]
    ScrollingList.Item: [0.76, 0.71]
    Breadcrumb.Item · spark-ui/components: [0.71, 0.55]
    NavigationMenuItem · base-ui/react: [0.71, 0.63]
    NavigationMenuItem · bits-ui: [0.68, 0.44]
    NavigationMenuItem · radix-ui/react-navigation-menu: [0.56, 0.39]
    Breadcrumb.Item · antd: [0.53, 0.54]
    InternalBreadcrumbItem: [0.53, 0.55]
```

The most similar is Li · docs. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | — |
| [ScrollingList.Item](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | — |
| [Breadcrumb.Item · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 75.4 | Both are list items. Both have a list item that can show content. | Only this one has room for content in a list item. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 80.3 | Both are list items. Both have a list item that can show content. | Only this one has room for content in a list item. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only NavigationMenuItem · bits-ui can appear only sometimes, and has room for content. |
| [NavigationMenuItem · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.0 | Both are list items. Both have a list item that can show content. | Only this one has room for content in a list item. Only NavigationMenuItem · @radix-ui/react-navigation-menu can appear elsewhere on the page. |
| [Breadcrumb.Item · antd](../rhodist-pilot-ant-design/antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only Breadcrumb.Item · antd can appear only sometimes, has text that can show content, and has text in a list item. |
| [InternalBreadcrumbItem](../rhodist-pilot-ant-design/antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only InternalBreadcrumbItem can appear only sometimes, has text that can show content, and has text in a list item. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
