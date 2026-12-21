---
name: ScrollAreaScrollbar
repository: mui/base-ui
source: scroll-area/scrollbar/ScrollAreaScrollbar.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.83
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollAreaScrollbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollAreaScrollbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ScrollAreaScrollbar"]{1.0000, 1.0000, 0.8800, 0.5714, 0.8572, 0.6667, 1.0000, 0.4000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 44. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ScrollAreaScrollbar.mjs:24`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ScrollAreaScrollbar.mjs:25`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ScrollAreaScrollbar.mjs:28`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 18952 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ScrollAreaScrollbarContext.Provider"] --> c["ScrollAreaScrollbar"]
```

## Similarity

```mermaid
quadrantChart
    title ScrollAreaScrollbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollAreaScrollbar: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusSentinel: [0.35, 0.34]
    TabGroup: [0.35, 0.42]
    SparkChip: [0.34, 0.46]
    ButtonUIView: [0.27, 0.39]
    SliderHandleUIControlDeprecated: [0.27, 0.36]
    SparkAwarenessCard: [0.27, 0.46]
    Icon: [0.24, 0.43]
    A11ySkeleton: [0.23, 0.06]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-vue-focussentinel.md) | @headlessui/vue | Vue | 74.4 | Both can be hidden, be pressed, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in FocusSentinel: what it is made of. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-vue-tabgroup.md) | @headlessui/vue | Vue | 78.8 | Both can be hidden, be pressed, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in TabGroup: what it is made of. |
| [SparkChip](../rhodist-pilot-spark-ios/sparkcomponentchip-sparkchip.md) | SparkComponentChip | SwiftUI | 81.5 | Both can be hidden, be pressed and appear only sometimes. | Only this one can show content. Not found in this one: what it is for and what it is made of. |
| [ButtonUIView](../rhodist-pilot-spark-ios/spark-buttonuiview.md) | Spark | UIKit | 77.2 | Both can be hidden and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for and what it is made of. |
| [SliderHandleUIControlDeprecated](../rhodist-pilot-spark-ios/spark-sliderhandleuicontroldeprecated.md) | Spark | UIKit | 75.4 | Both can be hidden and be pressed. | Only this one can appear only sometimes and show content. Not found in this one: what it is for and what it is made of. |
| [SparkAwarenessCard](../rhodist-pilot-spark-ios/sparkcomponentcard-sparkawarenesscard.md) | SparkComponentCard | SwiftUI | 81.2 | Both can be hidden, be pressed and appear only sometimes. | Only this one can show content. Only SparkAwarenessCard can appear elsewhere on the page. Not found in this one: what it is for and what it is made of. Not found in SparkAwarenessCard: what it is for. |
| [Icon](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) | @ant-design/icons | React | 79.4 | Both can be hidden, be pressed, appear only sometimes and show content. | Only Icon has an image that can take focus, and has an icon that can draw a picture. Not found in this one: what it is for and what it is made of. |
| [A11ySkeleton](../rhodist-pilot-spark-web/spark-a11yskeleton.md) | spark | React | 57.5 | Both can be hidden, appear only sometimes and show content. | Only this one can be pressed. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
