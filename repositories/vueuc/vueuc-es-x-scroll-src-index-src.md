---
name: Src
repository: vueuc
source: es/x-scroll/src/index.js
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

# Src

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Src
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Src"]{1.0000, 1.0000, 0.0000, 0.7143, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, onScroll. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 16.0 KB of code from outside its repository, mostly from css-render, @emotion/hash, @css-render/vue3-ssr. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:39`: Expected expression to be used

### Impact

```mermaid
flowchart LR
  c["Src"] --> u0["Tabs"]
```

**Components built on Src**

- [Tabs](../rhodist-pilot-naive-ui/naive-ui-tabs.md)

## Similarity

```mermaid
quadrantChart
    title Src
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Src: [0.93, 0.50] radius: 8, color: #1a7f37
    PrimaryScrollableTabRow: [0.25, 0.37]
    ScrollableTabRowImpl: [0.25, 0.22]
    SecondaryScrollableTabRow: [0.25, 0.37]
    AllComponentsShowcase: [0.24, 0.03]
    ForwardBubbleList: [0.23, 0.27]
    NzTableInnerScroll: [0.23, 0.24]
    DropdownMenuContent: [0.22, 0.37]
    Header: [0.20, 0.31]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PrimaryScrollableTabRow](../compose-material3/material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Not found in either: what it is for. |
| [ScrollableTabRowImpl](../compose-material3/material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content. | Not found in either: what it is for. |
| [SecondaryScrollableTabRow](../compose-material3/material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Not found in either: what it is for. |
| [AllComponentsShowcase](../rhodist-pilot-spark-android/catalog-allcomponentsshowcase.md) | catalog | Jetpack Compose | 50.2 | Both can scroll. | Only this one can show content. Not found in either: what it is for. |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll and show content. | Only ForwardBubbleList can appear only sometimes. Not found in either: what it is for. |
| [NzTableInnerScroll](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerscroll.md) | ng-zorro-antd | Angular | 65.0 | Both can scroll and show content. | Only NzTableInnerScroll can appear only sometimes, and has a row group in a table. Not found in either: what it is for. |
| [DropdownMenuContent](../compose-material3/material3-dropdownmenucontent.md) | material3 | Jetpack Compose | 73.1 | Both can scroll and show content. | Not found in either: what it is for. |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll and show content. | Only Header can appear only sometimes, and has a row group in a table and a row in a row group. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
