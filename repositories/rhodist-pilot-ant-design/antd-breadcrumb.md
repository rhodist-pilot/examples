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
rhodist version: source-42e1f44fabbe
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

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 220799 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30936 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 563.0 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @rc-component/menu. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: separator (slot), dropdownIcon (slot), itemRender (slot). _Effort: large._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, params, separator, dropdownIcon, style, className, rootClassName, children, routes, items, classNames, styles, itemRender. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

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
    Breadcrumb · spark-ui/components: [0.34, 0.46]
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
| [Breadcrumb · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 77.4 | Both are navigations. Both have a list that can show content, and have a list in a navigation and a navigation. | Only this one has a list item that can show content, has text that can show content, and has room for content in a list. Only Breadcrumb · @spark-ui/components has a navigation that can carry a label. |
| [WaStepper](../rhodist-pilot-webawesome/awesome-me-webawesome-wastepper.md) | @awesome.me/webawesome | Lit | 75.9 | Both are navigations. Both have a list that can show content, have text that can show content, and have a list in a navigation and room for content in a list. | Only this one has a list item that can show content, and has room for content in a list item and text in a list item. Only WaStepper has a navigation that can be pressed and carry a label, and has a group that can be pressed. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
