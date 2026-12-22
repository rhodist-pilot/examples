---
name: Breadcrumb
repository: rhodist-pilot/naive-ui
source: src/breadcrumb/src/Breadcrumb.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 75.96
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - usage examples
  - usage guidance
very similar components:
  - Breadcrumb · @spark-ui/components
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Breadcrumb

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Breadcrumb
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Breadcrumb"]{1.0000, 1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: separator. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 19193 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Breadcrumb
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Breadcrumb · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb · spark-ui/components: [0.82, 0.54]
    Pagination: [0.52, 0.60]
    ProgressTracker: [0.52, 0.66]
    NavigationMenu · bits-ui: [0.44, 0.44]
    NavigationMenu · radix-ui/react-navigation-menu: [0.43, 0.54]
    WaStepper: [0.43, 0.50]
    WaBreadcrumb: [0.37, 0.45]
    Breadcrumb · antd: [0.35, 0.56]
```

The most similar is Breadcrumb · @spark-ui/components. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb.md) | @spark-ui/components | React | 78.2 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation. | Only this one has room for content in a list. |
| [Pagination](../rhodist-pilot-spark-web/spark-ui-components-pagination.md) | @spark-ui/components | React | 82.1 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can carry a label. |
| [ProgressTracker](../rhodist-pilot-spark-web/spark-ui-components-progresstracker.md) | @spark-ui/components | React | 85.7 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can carry a label. |
| [NavigationMenu · bits-ui](../rhodist-pilot-bits-ui/bits-ui-navigationmenu.md) | bits-ui | Svelte | 72.4 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation and room for content in a list. Only NavigationMenu · bits-ui can appear only sometimes, has a navigation that can show content, and has room for content in a navigation. |
| [NavigationMenu · @radix-ui/react-navigation-menu](../rhodist-pilot-primitives/radix-ui-react-navigation-menu-navigationmenu.md) | @radix-ui/react-navigation-menu | React | 78.2 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation and room for content in a list. Only NavigationMenu · @radix-ui/react-navigation-menu can appear elsewhere on the page, and has a navigation that can show content. |
| [WaStepper](../rhodist-pilot-webawesome/awesome-me-webawesome-wastepper.md) | @awesome.me/webawesome | Lit | 75.9 | Both are navigations. Both have a navigation that can carry a label, have a list that can show content, and have a list in a navigation and room for content in a list. | Only WaStepper has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both can show content, and have a navigation that can carry a label. | Only this one has a list that can show content, and has a list in a navigation and room for content in a list. Only WaBreadcrumb has a navigation that can show content, and has text that can be hidden and show content. |
| [Breadcrumb · antd](../rhodist-pilot-ant-design/antd-breadcrumb.md) | antd | React | 79.8 | Both are navigations. Both have a list that can show content, and have a list in a navigation, room for content in a list and a navigation. | Only this one has a navigation that can carry a label. Only Breadcrumb · antd has a list item that can show content, has text that can show content, and has room for content in a list item. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
