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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, scrollOffset, scrollRange, rtl, onScroll, onStartMove, onStopMove, horizontal, style, thumbStyle, spinSize, containerSize, showScrollBar. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 27.7 KB of code from outside its repository, mostly from @rc-component/util, is-mobile, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ScrollBar.js:169`: React Hook useEffect has missing dependencies: 'horizontal', 'containerSize', 'onStopMove', 'isLTR', and 'onScroll'
  - `ScrollBar.js:212`: React Hook useEffect has a missing dependency: 'delayHidden'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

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
    ContextMenuTrigger: [0.24, 0.62]
    Mermaid: [0.23, 0.58]
    Popup: [0.23, 0.41]
    NzRateItem: [0.22, 0.51]
    ScrollAreaRoot: [0.22, 0.64]
    ScrollAreaThumb: [0.22, 0.83]
    App: [0.22, 0.27]
    Checkbox: [0.22, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover and be pressed. | Only ContextMenuTrigger can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [Mermaid](../ant-design-x/ant-design-x-mermaid.md) | @ant-design/x | React | 73.3 | Both can react to hover and be pressed. | Only Mermaid can appear only sometimes and show content. Not found in either: what it is for. |
| [Popup](../react-component-trigger/rc-component-trigger-popup.md) | @rc-component/trigger | React | 63.1 | Both can react to hover and be pressed. | Only Popup can appear only sometimes and show content. Not found in either: what it is for. |
| [NzRateItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzrateitem.md) | ng-zorro-antd | Angular | 69.0 | Both can react to hover and be pressed. | Only NzRateItem can show content. Not found in either: what it is for. |
| [ScrollAreaRoot](../mui-base-ui/base-ui-react-scrollarearoot.md) | @base-ui/react | React | 77.2 | Both can react to hover and be pressed. | Only ScrollAreaRoot can show content. Not found in either: what it is for. |
| [ScrollAreaThumb](../mui-base-ui/base-ui-react-scrollareathumb.md) | @base-ui/react | React | 88.7 | Both can react to hover and be pressed. | Only ScrollAreaThumb can show content. Not found in either: what it is for. |
| [App](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) | playground-react | React | 54.9 | Both can react to hover and be pressed. | Only App can appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [Checkbox](../rhodist-pilot-ant-design/antd-checkbox.md) | antd | React | 80.0 | Both can react to hover and be pressed. | Only Checkbox can appear only sometimes, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
