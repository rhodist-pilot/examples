---
name: RouterLink
repository: vuejs/router
source: dist/vue-router.mjs
framework: Vue
written or installed: installed
author: posva13@gmail.com
score: 79.68
findings:
  - component description
  - input documentation
  - loading state handling
  - simple functions
  - small files
  - ssr compatibility
very similar components: none
component version: 4.6.5
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RouterLink

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RouterLink
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RouterLink"]{1.0000, 1.0000, 1.0000, 0.0000, 1.0000, 0.5833, 1.0000, 0.7500, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, replace, activeClass, exactActiveClass, custom, ariaCurrentValue, viewTransition. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 126. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1323 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 90385 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13513 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 4.3.2 | installed from vuejs/router | 78.9 |

## Similarity

```mermaid
quadrantChart
    title RouterLink
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RouterLink: [0.93, 0.50] radius: 8, color: #1a7f37
    Breadcrumb.CurrentPage: [0.64, 0.48]
    MobileLink: [0.63, 0.33]
    Link · naive-ui: [0.58, 0.45]
    NavigationMenuLink: [0.57, 0.37]
    Link · next: [0.56, 0.43]
    TextLink: [0.50, 0.56]
    Anchor.Link: [0.50, 0.45]
    Breadcrumb.Link: [0.48, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Breadcrumb.CurrentPage](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-currentpage.md) | @spark-ui/components | React | 78.4 | Both are links. Both have a link that can mark the current item, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, has a link that can be pressed, and has room for content. Only Breadcrumb.CurrentPage has a link that can be disabled. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, has a link that can mark the current item, and has room for content. |
| [Link · naive-ui](../rhodist-pilot-naive-ui/naive-ui-link.md) | naive-ui | Vue | 76.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can mark the current item. Only Link · naive-ui has a link that can carry a label. |
| [NavigationMenuLink](../rhodist-pilot-bits-ui/bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both are links. Both have a link that can mark the current item, be pressed, show content and go somewhere. | Only NavigationMenuLink has a link that can react to focus, respond to keys and react to hover. |
| [Link · next](../vercel-next-js/next-link.md) | next | React | 75.7 | Both are links. Both have a link that can be pressed, show content and go somewhere, and have room for content in a link. | Only this one has a link that can mark the current item, and has room for content. Only Link · next has a link that can react to hover. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can mark the current item and be pressed. |
| [Anchor.Link](../rhodist-pilot-ant-design/antd-anchor-link.md) | antd | React | 76.5 | Both are links. Both have a link that can be pressed, show content and go somewhere. | Only this one has a link that can mark the current item, and has room for content in a link. Only Anchor.Link has a link that can carry a label and open somewhere else. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere, and have room for content in a link. | Only this one can appear only sometimes, and has a link that can mark the current item and be pressed. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
