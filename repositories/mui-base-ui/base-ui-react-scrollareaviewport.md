---
name: ScrollAreaViewport
repository: mui/base-ui
source: scroll-area/viewport/ScrollAreaViewport.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.17
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - loading state handling
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollAreaViewport

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollAreaViewport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ScrollAreaViewport"]{1.0000, 0.8000, 0.5714, 0.8572, 0.6667, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 46. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `ScrollAreaViewport.mjs:69`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ScrollAreaViewport.mjs:70`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ScrollAreaViewport.mjs:71`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 25908 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ScrollAreaViewportContext.Provider"] --> c["ScrollAreaViewport"]
```

## Similarity

```mermaid
quadrantChart
    title ScrollAreaViewport
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollAreaViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSlider: [0.20, 0.21]
    Monthrange: [0.19, 0.16]
    WaScroller: [0.18, 0.47]
    NzRate: [0.17, 0.33]
    Toast: [0.16, 0.37]
    List: [0.16, 0.39]
    CarouselDots: [0.15, 0.27]
    Command: [0.15, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzSlider](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzslider.md) | ng-zorro-antd | Angular | 61.6 | Both can react to hover, respond to keys, take focus and show content. | Only this one can scroll. Only NzSlider can appear only sometimes. Not found in either: what it is for. |
| [Monthrange](../rhodist-pilot-naive-ui/naive-ui-monthrange.md) | naive-ui | Vue | 58.9 | Both can scroll, react to hover, respond to keys and take focus. | Only Monthrange can react to focus, be hidden and be pressed. Not found in either: what it is for. |
| [WaScroller](../rhodist-pilot-webawesome/awesome-me-webawesome-wascroller.md) | @awesome.me/webawesome | Lit | 77.3 | Both can scroll, respond to keys, take focus and show content. | Only this one can react to hover. Only WaScroller can be hidden, has a region that can carry a label, and has room for content in a region. Not found in this one: what it is for. |
| [NzRate](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrate.md) | ng-zorro-antd | Angular | 69.1 | Both can react to hover, respond to keys and take focus. | Only this one can scroll and show content. Only NzRate has a list that can react to focus, and has a list item in a list. Not found in this one: what it is for. |
| [Toast](../rhodist-pilot-primitives/radix-ui-react-toast-toast.md) | @radix-ui/react-toast | React | 71.5 | Both can react to hover, respond to keys, take focus and show content. | Only this one can scroll. Only Toast can appear elsewhere on the page, has a list item that can be pressed, and has text in a status. Not found in this one: what it is for. |
| [List](../react-component-virtual-list/rc-component-virtual-list-list.md) | @rc-component/virtual-list | React | 72.3 | Both can scroll, react to hover and show content. | Only this one can respond to keys and take focus. Only List can be pressed and appear only sometimes. Not found in either: what it is for. |
| [CarouselDots](../rhodist-pilot-naive-ui/naive-ui-carouseldots.md) | naive-ui | Vue | 65.4 | Both can react to hover, respond to keys and take focus. | Only this one can scroll and show content. Only CarouselDots has a button that can be selected and be pressed, and has a button in a tab list. Not found in this one: what it is for. |
| [Command](../rhodist-pilot-bits-ui/bits-ui-command.md) | bits-ui | Svelte | 73.1 | Both can respond to keys, take focus and show content. | Only this one can scroll and react to hover. Only Command can appear only sometimes, and has room for content in an application and text in an application. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
