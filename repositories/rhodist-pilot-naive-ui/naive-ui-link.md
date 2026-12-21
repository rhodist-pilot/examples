---
name: Link
repository: rhodist-pilot/naive-ui
source: src/anchor/src/Link.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 76.71
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Link

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Link
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Link"]{1.0000, 1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, href. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.7 KB of code from outside its repository, most of it from vooks. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Link
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Link · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    MobileLink: [0.69, 0.38]
    Anchor.Link: [0.67, 0.50]
    NzAnchorLink: [0.62, 0.48]
    RouterLink: [0.58, 0.55]
    Link · next: [0.58, 0.48]
    TextLink: [0.54, 0.61]
    Breadcrumb.Link: [0.52, 0.54]
    WaPage: [0.50, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can carry a label, and has room for content. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both are links. Both have a link that can carry a label, be pressed, show content and go somewhere. | Only this one has room for content in a link. Only Anchor.Link can appear only sometimes, and has a link that can open somewhere else. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both are links. Both have a link that can carry a label, be pressed, show content and go somewhere. | Only this one has room for content in a link. Only NzAnchorLink has a link that can open somewhere else, has text that can show content, and has text in a link. |
| [RouterLink](../vuejs-router/vue-router-routerlink.md) | vue-router | Vue | 79.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can carry a label. Only RouterLink can appear only sometimes, and has a link that can mark the current item. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can carry a label, and has room for content. Only Link · next can appear only sometimes, and has a link that can react to hover. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a link that can carry a label and be pressed, and has room for content. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one has a link that can carry a label and be pressed, and has room for content. |
| [WaPage](../rhodist-pilot-webawesome/awesome-me-webawesome-wapage.md) | @awesome.me/webawesome | Lit | 63.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can carry a label. Only WaPage has a navigation that can work in a form and show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
