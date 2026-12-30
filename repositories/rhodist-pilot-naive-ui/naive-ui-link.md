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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: title, href. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.7 KB of code from outside its repository, mostly from vooks. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
