---
name: TeleportStub
repository: vuejs/test-utils
source: dist/vue-test-utils.esm-bundler.mjs
framework: Vue
written or installed: installed
author: lachlan.miller.1990@outlook.com
score: 61.35
findings:
  - component description
  - element access
  - loading state handling
  - no dynamic code
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - tree shakability
very similar components: none
component version: 2.6.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TeleportStub

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TeleportStub
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["TeleportStub"]{1.0000, 0.5000, 0.0000, 0.5000, 0.5833, 1.0000, 0.5000, 0.2500, 0.8261}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 249629 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38064 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 495. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 5940 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Security

- **Dynamic code execution.** Remove eval and its equivalents (dynamic Function construction, string-form timers). They execute arbitrary code and create severe injection risk. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TeleportStub
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TeleportStub: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.54]
    A · naive-ui: [0.03, 0.68]
    A11yAccordion: [0.03, 0.47]
    A11yAlertDialog: [0.03, 0.47]
    A11yAvatar: [0.03, 0.42]
    A11yBadge: [0.03, 0.47]
    A11yBreadcrumb: [0.03, 0.47]
    A11yButton: [0.03, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
