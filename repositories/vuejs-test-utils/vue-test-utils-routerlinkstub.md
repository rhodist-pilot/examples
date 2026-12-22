---
name: RouterLinkStub
repository: vuejs/test-utils
source: dist/vue-test-utils.esm-bundler.mjs
framework: Vue
written or installed: installed
author: lachlan.miller.1990@outlook.com
score: 74.8
findings:
  - component description
  - composed content
  - input documentation
  - loading state handling
  - no dynamic code
  - simple functions
  - small files
  - ssr compatibility
  - tree shakability
very similar components:
  - Link · @repo/ssr-testing
  - Link · @repo/ssr-testing
  - LinkBox.Link
  - MenuLinkItem
  - TextLink
component version: 2.6.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RouterLinkStub

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RouterLinkStub
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RouterLinkStub"]{1.0000, 1.0000, 1.0000, 0.0000, 0.5000, 0.5833, 1.0000, 0.7500, 0.3750, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, custom. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 249629 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38064 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 495. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 5940 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Security

- **Dynamic code execution.** Remove eval and its equivalents (dynamic Function construction, string-form timers). They execute arbitrary code and create severe injection risk. _Effort: medium._

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 2.4.3 | installed from vuejs/test-utils | 70.6 |

## Similarity

```mermaid
quadrantChart
    title RouterLinkStub
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RouterLinkStub: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuLinkItem: [0.84, 0.70]
    Link · repo/ssr-testing: [0.80, 0.21]
    Link · repo/ssr-testing: [0.80, 0.21]
    LinkBox.Link: [0.80, 0.59]
    TextLink: [0.75, 0.65]
    Breadcrumb.Link: [0.67, 0.58]
    MobileLink: [0.60, 0.41]
    LinkSlottable: [0.57, 0.18]
```

The most similar is MenuLinkItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [MenuLinkItem](../mui-base-ui/base-ui-react-menulinkitem.md) | @base-ui/react | React | 87.1 | Both are links. Both can appear only sometimes, and have a link that can show content and go somewhere. | — |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. |
| [Link · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-link.md) | @repo/ssr-testing | React | 57.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. |
| [LinkBox.Link](../rhodist-pilot-spark-web/spark-ui-components-linkbox-link.md) | @spark-ui/components | React | 80.0 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. |
| [TextLink](../rhodist-pilot-spark-web/spark-ui-components-textlink.md) | @spark-ui/components | React | 83.5 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. Only TextLink has room for content in a link. |
| [Breadcrumb.Link](../rhodist-pilot-spark-web/spark-ui-components-breadcrumb-link.md) | @spark-ui/components | React | 79.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. Only Breadcrumb.Link has room for content in a link. |
| [MobileLink](../rhodist-pilot-bits-ui/docs-mobilelink.md) | docs | Svelte | 69.4 | Both are links. Both have a link that can show content and go somewhere. | Only this one can appear only sometimes. Only MobileLink has a link that can be pressed, and has room for content in a link. |
| [LinkSlottable](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkslottable.md) | @repo/ssr-testing | React | 55.5 | Both are links. Both can show content, and have a link that can go somewhere. | Only this one can appear only sometimes, and has a link that can show content. Only LinkSlottable has text in a link. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
