---
name: VResizeObserver
repository: vueuc
source: es/resize-observer/src/VResizeObserver.js
framework: Vue
written or installed: installed
author: 07akioni
score: 80.79
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input documentation
very similar components: none
component version: 0.4.66
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# VResizeObserver

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VResizeObserver
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["VResizeObserver"]{1.0000, 1.0000, 0.0000, 0.7143, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onResize. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 21.8 KB of code from outside its repository, mostly from @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["VResizeObserver"] --> u0["Avatar"]
  c --> u1["Carousel"]
  c --> u2["Grid"]
  c --> u3["Input"]
  c --> u4["Marquee"]
  c --> u5["Menu"]
  c --> u6["Scrollbar"]
  c --> u7["Tabs"]
  c --> u8["VirtualList"]
  c --> u9["XScrollbar"]
```

**Components built on VResizeObserver**

- [Avatar](../rhodist-pilot-naive-ui/naive-ui-avatar.md)
- [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md)
- [Grid](../rhodist-pilot-naive-ui/naive-ui-grid.md)
- [Input](../rhodist-pilot-naive-ui/naive-ui-input.md)
- [Marquee](../rhodist-pilot-naive-ui/naive-ui-marquee.md)
- [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md)
- [Scrollbar](../rhodist-pilot-naive-ui/naive-ui-scrollbar.md)
- [Tabs](../rhodist-pilot-naive-ui/naive-ui-tabs.md)
- [VirtualList](vueuc-virtuallist.md)
- [XScrollbar](../rhodist-pilot-naive-ui/naive-ui-xscrollbar.md)

## Similarity

```mermaid
quadrantChart
    title VResizeObserver
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VResizeObserver: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.09, 0.36]
    Accordion: [0.09, 0.19]
    AccordionContent: [0.09, 0.28]
    AccordionItem: [0.09, 0.30]
    Affix · antd: [0.09, 0.48]
    Affix · naive-ui: [0.09, 0.25]
    Ai: [0.09, 0.60]
    AlertDescription: [0.09, 0.08]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both have room for content. | Only A can show content. Not found in either: what it is for. |
| [Accordion](../rhodist-pilot-bits-ui/bits-ui-accordion.md) | bits-ui | Svelte | 62.2 | Both have room for content. | Only Accordion can appear only sometimes and show content. Not found in either: what it is for. |
| [AccordionContent](../rhodist-pilot-bits-ui/bits-ui-accordioncontent.md) | bits-ui | Svelte | 67.8 | Both have room for content. | Only AccordionContent can appear only sometimes and show content. Not found in either: what it is for. |
| [AccordionItem](../rhodist-pilot-bits-ui/bits-ui-accordionitem.md) | bits-ui | Svelte | 68.7 | Both have room for content. | Only AccordionItem can appear only sometimes and show content. Not found in either: what it is for. |
| [Affix · antd](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both have room for content. | Only Affix · antd can be hidden, appear only sometimes and show content. Not found in either: what it is for. |
| [Affix · naive-ui](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both have room for content. | Only Affix · naive-ui can show content. Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both have room for content. | Only Ai can show content. Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both have room for content. | Only AlertDescription can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
