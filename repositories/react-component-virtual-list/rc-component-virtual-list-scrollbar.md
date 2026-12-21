---
name: ScrollBar
repository: react-component/virtual-list
source: es/ScrollBar.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 68.67
findings:
  - component description
  - composed content
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - tree shakability
very similar components: none
component version: 1.6.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ScrollBar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ScrollBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["ScrollBar"]{1.0000, 0.8143, 0.0000, 0.5952, 0.7750, 1.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, scrollOffset, scrollRange, rtl, onScroll, onStartMove, onStopMove, horizontal, style, thumbStyle, spinSize, containerSize, showScrollBar. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 27.7 KB of code from outside its repository, most of it from @rc-component/util, is-mobile, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 28. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `ScrollBar.js:169`: React Hook useEffect has missing dependencies: 'horizontal', 'containerSize', 'onStopMove', 'isLTR', and 'onScroll'
  - `ScrollBar.js:212`: React Hook useEffect has a missing dependency: 'delayHidden'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["ScrollBar"] --> u0["List"]
```

**Components built on ScrollBar**

- [List](rc-component-virtual-list-list.md)

## Similarity

```mermaid
quadrantChart
    title ScrollBar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ScrollBar: [0.93, 0.50] radius: 8, color: #1a7f37
    ContextMenuTrigger: [0.24, 0.61]
    Mermaid: [0.23, 0.58]
    Popup: [0.23, 0.41]
    NzRateItem: [0.22, 0.51]
    ScrollAreaRoot: [0.22, 0.63]
    ScrollAreaThumb: [0.22, 0.81]
    App: [0.22, 0.27]
    Checkbox: [0.22, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 75.1 | Both can react to hover and be pressed. | Only ContextMenuTrigger can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [Mermaid](../ant-design-x/ant-design-x-mermaid.md) | @ant-design/x | React | 73.3 | Both can react to hover and be pressed. | Only Mermaid can appear only sometimes and show content. Not found in either: what it is for. |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | @rc-component/trigger | React | 63.1 | Both can react to hover and be pressed. | Only Popup can appear only sometimes and show content. Not found in either: what it is for. |
| [NzRateItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrateitem.md) | ng-zorro-antd | Angular | 69.0 | Both can react to hover and be pressed. | Only NzRateItem can show content. Not found in either: what it is for. |
| [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) | @base-ui/react | React | 76.3 | Both can react to hover and be pressed. | Only ScrollAreaRoot can show content. Not found in either: what it is for. |
| [ScrollAreaThumb](../mui-base-ui/base-ui-react-scrollareathumb.md) | @base-ui/react | React | 87.5 | Both can react to hover and be pressed. | Only ScrollAreaThumb can show content. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover and be pressed. | Only App can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover and be pressed. | Only Checkbox can appear only sometimes, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
