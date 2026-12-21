---
name: Src
repository: vueuc
source: es/overflow/src/index.js
framework: Vue
written or installed: installed
author: 07akioni
score: 77.91
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input documentation
  - simple functions
very similar components: none
component version: 0.4.66
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Src

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Src
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Src"]{1.0000, 1.0000, 0.0000, 0.7143, 0.7625, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: getCounter, getTail, updateCounter, onUpdateCount, onUpdateOverflow. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 16.0 KB of code from outside its repository, most of it from css-render, @emotion/hash, @css-render/vue3-ssr. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 29. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Src"] --> u0["Menu"]
  c --> u1["Selection"]
```

**Components built on Src**

- [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md)
- [Selection](../rhodist-pilot-naive-ui/naive-ui-selection.md)

## Similarity

```mermaid
quadrantChart
    title Src
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Src: [0.93, 0.50] radius: 8, color: #1a7f37
    Callout: [0.40, 0.20]
    Menu: [0.40, 0.03]
    NzSpace: [0.40, 0.34]
    NzTreeNode: [0.40, 0.28]
    WaPopup: [0.40, 0.39]
    NzCodeEditor: [0.36, 0.26]
    NzSpin: [0.36, 0.40]
    AccordionDemoTransitions: [0.36, 0.10]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Callout](../rhodist-pilot-bits-ui/docs-callout.md) | docs | Svelte | 59.6 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpace](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspace.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzTreeNode](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreenode.md) | ng-zorro-antd | Angular | 64.5 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [WaPopup](../rhodist-pilot-webawesome/awesome-me-webawesome-wapopup.md) | @awesome.me/webawesome | Lit | 71.4 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzCodeEditor](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodeeditor.md) | ng-zorro-antd | Angular | 63.8 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpin](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspin.md) | ng-zorro-antd | Angular | 72.0 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [AccordionDemoTransitions](../rhodist-pilot-bits-ui/docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content, and have text. | Only this one has room for content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
