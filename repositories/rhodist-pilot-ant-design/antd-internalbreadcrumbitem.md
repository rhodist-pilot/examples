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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, href, menu, dropdownProps, dropdownIcon, onClick, className, style, children, separator, key. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 209951 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 29697 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 561.2 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: dropdownIcon (slot), separator (slot). _Effort: large._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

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
