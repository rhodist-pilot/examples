---
name: Breadcrumb
repository: rhodist-pilot/ant-design
source: components/breadcrumb/Breadcrumb.tsx
framework: React
written or installed: written
owner: none
score: 79.76
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - validated urls
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Breadcrumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Breadcrumb"]{1.0000, 1.0000, 0.6768, 0.7164, 0.6462, 0.5000, 0.7417, 1.0000, 0.8000, 0.1923, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 220.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 563.0 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: separator (slot), dropdownIcon (slot), itemRender (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, style, rootClassName, children, routes. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["BreadcrumbContext.Provider"] --> c["Breadcrumb"]
  p1["BreadcrumbSeparator"] --> c
  p2["InternalBreadcrumbItem"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Breadcrumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Conversations: [0.42, 0.43]
    Pagination: [0.42, 0.54]
    ProgressTracker: [0.42, 0.60]
    Breadcrumb.Item: [0.38, 0.42]
    InternalBreadcrumbItem: [0.38, 0.43]
    Breadcrumb · naive-ui: [0.35, 0.44]
    Breadcrumb · spark-ui/components: [0.34, 0.47]
    WaStepper: [0.32, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Conversations](../ant-design-x/ant-design-x-conversations.md) | @ant-design/x | React | 75.3 | Both can appear only sometimes, have a list that can show content, and have text that can show content. | This one is a navigation and Conversations is a list. Only this one has a list in a navigation, room for content in a list item and text in a list item. Only Conversations has a separator in a list and text in a separator. |
| [Pagination](../rhodist-pilot-spark-web/spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a list item that can show content, has text that can show content, and has room for content in a list item. |
| [ProgressTracker](../rhodist-pilot-spark-web/spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a list item that can show content, has text that can show content, and has room for content in a list item. |
| [Breadcrumb.Item](antd-breadcrumb-item.md) | antd | React | 75.0 | Both have a list item that can show content, have text that can show content, and have room for content in a list item and text in a list item. | This one is a navigation and Breadcrumb.Item is a list item. Only this one has a list that can show content, and has a list in a navigation and room for content in a list. |
| [InternalBreadcrumbItem](antd-internalbreadcrumbitem.md) | antd | React | 75.5 | Both have a list item that can show content, have text that can show content, and have room for content in a list item and text in a list item. | This one is a navigation and InternalBreadcrumbItem is a list item. Only this one has a list that can show content, and has a list in a navigation and room for content in a list. |
| [Breadcrumb · naive-ui](../rhodist-pilot-naive-ui/naive-ui-breadcrumb.md) | naive-ui | Vue | 76.0 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a list item that can show content, has text that can show content, and has room for content in a list item. Only Breadcrumb · naive-ui has a navigation that can carry a label. |
| [Breadcrumb · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 78.2 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a list item that can show content, has text that can show content, and has room for content in a list. Only Breadcrumb · @spark-ui/components has a navigation that can carry a label. |
| [WaStepper](../rhodist-pilot-webawesome/awesome-me-webawesome-wastepper.md) | @awesome.me/webawesome | Lit | 75.9 | Both are navigations. Both have a list that can show content, have text that can show content, and have a list in a navigation and room for content in a list. | Only this one has a list item that can show content, and has room for content in a list item and text in a list item. Only WaStepper has a navigation that can be pressed and carry a label, and has a group that can be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
