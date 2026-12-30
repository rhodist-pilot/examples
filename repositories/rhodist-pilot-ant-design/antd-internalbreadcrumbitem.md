---
name: InternalBreadcrumbItem
repository: rhodist-pilot/ant-design
source: components/breadcrumb/BreadcrumbItem.tsx
framework: React
written or installed: written
owner: none
score: 75.52
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - usage examples
  - usage guidance
  - validated urls
very similar components:
  - Breadcrumb.Item
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# InternalBreadcrumbItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InternalBreadcrumbItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["InternalBreadcrumbItem"]{1.0000, 0.7500, 0.2143, 0.6462, 0.5000, 1.0000, 1.0000, 1.0000, 0.3636, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, href, menu, dropdownProps, dropdownIcon, onClick, className, style, children, separator, key. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 210.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 29.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 561.2 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: dropdownIcon (slot), separator (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BreadcrumbSeparator"] --> c["InternalBreadcrumbItem"]
  p1["Dropdown"] --> c
  c --> u0["Breadcrumb"]
  c --> u1["Breadcrumb.Item"]
```

**Components built on InternalBreadcrumbItem**

- [Breadcrumb](antd-breadcrumb.md)
- [Breadcrumb.Item](antd-breadcrumb-item.md)

## Similarity

```mermaid
quadrantChart
    title InternalBreadcrumbItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InternalBreadcrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb.Item · antd: [0.83, 0.49]
    NavigationMenuItem · bits-ui: [0.59, 0.39]
    Li · docs: [0.53, 0.17]
    Li · naive-ui: [0.53, 0.45]
    ScrollingList.Item: [0.53, 0.66]
    Breadcrumb.Item · spark-ui/components: [0.50, 0.51]
    NavigationMenuItem · base-ui/react: [0.50, 0.60]
    NavigationMenuItem · radix-ui/react-navigation-menu: [0.43, 0.36]
```

The most similar is Breadcrumb.Item · antd. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb.Item · antd](antd-breadcrumb-item.md) | antd | React | 75.0 | Both are list items. Both have a list item that can show content, have text that can show content, and have room for content in a list item. | — |
| [NavigationMenuItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenuitem.md) | bits-ui | Svelte | 68.7 | Both are list items. Both can appear only sometimes, have a list item that can show content, and have room for content in a list item. | Only this one has text that can show content, and has text in a list item. Only NavigationMenuItem · bits-ui has room for content. |
| [Li · docs](../rhodist-pilot-bits-ui/docs-li.md) | docs | Svelte | 55.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one can appear only sometimes, has text that can show content, and has text in a list item. |
| [Li · naive-ui](../rhodist-pilot-naive-ui/naive-ui-li.md) | naive-ui | Vue | 72.4 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one can appear only sometimes, has text that can show content, and has text in a list item. |
| [ScrollingList.Item](../rhodist-pilot-spark-web/spark-ui-components-scrollinglist-item.md) | @spark-ui/components | React | 84.9 | Both are list items. Both have a list item that can show content, and have room for content in a list item. | Only this one can appear only sometimes, has text that can show content, and has text in a list item. |
| [Breadcrumb.Item · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-item.md) | @spark-ui/components | React | 76.3 | Both are list items. Both have a list item that can show content. | Only this one has text that can show content, and has room for content in a list item and text in a list item. |
| [NavigationMenuItem · @base-ui/react](../mui-base-ui/base-ui-react-navigationmenuitem.md) | @base-ui/react | React | 81.4 | Both are list items. Both have a list item that can show content. | Only this one has text that can show content, and has room for content in a list item and text in a list item. |
| [NavigationMenuItem · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenuitem.md) | @radix-ui/react-navigation-menu | React | 66.9 | Both are list items. Both have a list item that can show content. | Only this one has text that can show content, and has room for content in a list item and text in a list item. Only NavigationMenuItem · @radix-ui/react-navigation-menu can appear elsewhere on the page. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
