---
name: NavigationMenuItem
repository: mui/base-ui
source: navigation-menu/item/NavigationMenuItem.mjs
framework: React
written or installed: installed
author: MUI Team
score: 81.37
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components:
  - Breadcrumb.Item
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NavigationMenuItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NavigationMenuItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NavigationMenuItem"]{1.0000, 0.8000, 0.5714, 0.8572, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 4 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `NavigationMenuItem.mjs:17`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NavigationMenuItem.mjs:18`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NavigationMenuItem.mjs:19`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

### Impact

```mermaid
flowchart LR
  p0["NavigationMenuItemContext.Provider"] --> c["NavigationMenuItem"]
```

## Similarity

```mermaid
quadrantChart
    title NavigationMenuItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NavigationMenuItem · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb.Item · spark-ui/components: [0.76, 0.42]
    Li · docs: [0.71, 0.07]
    Li · naive-ui: [0.71, 0.35]
    ScrollingList.Item: [0.71, 0.56]
    NavigationMenuItem · bits-ui: [0.64, 0.29]
    NavigationMenuItem · radix-ui/react-navigation-menu: [0.60, 0.26]
    Breadcrumb.Item · antd: [0.50, 0.39]
    InternalBreadcrumbItem: [0.50, 0.40]
```

The most similar is Breadcrumb.Item · @spark-ui/components. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb.Item · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both are list items. Both have a list item that can show content. | — |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content. | Only Li · docs has room for content in a list item. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both are list items. Both have a list item that can show content. | Only Li · naive-ui has room for content in a list item. |
| [ScrollingList.Item](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both are list items. Both have a list item that can show content. | Only ScrollingList.Item has room for content in a list item. |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both have a list item that can show content. | Only NavigationMenuItem · bits-ui can appear only sometimes, and has room for content in a list item and room for content. |
| [NavigationMenuItem · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both are list items. Both have a list item that can show content. | Only NavigationMenuItem · @radix-ui/react-navigation-menu can appear elsewhere on the page. |
| [Breadcrumb.Item · antd](../rhodist-pilot-ant-design/antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both have a list item that can show content. | Only Breadcrumb.Item · antd has text that can show content, and has room for content in a list item and text in a list item. |
| [InternalBreadcrumbItem](../rhodist-pilot-ant-design/antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both are list items. Both have a list item that can show content. | Only InternalBreadcrumbItem has text that can show content, and has room for content in a list item and text in a list item. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
