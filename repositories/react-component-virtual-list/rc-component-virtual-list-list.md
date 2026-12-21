---
name: List
repository: react-component/virtual-list
source: es/List.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 72.28
findings:
  - component description
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.6.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# List

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title List
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["List"]{1.0000, 0.7313, 0.1905, 0.5952, 0.7095, 1.0000, 0.8000, 0.3056, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, children, data, height, itemHeight, itemKey, component, direction, styles, showScrollBar, onScroll, ref, className, style. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 47.5 KB of code from outside its repository, most of it from @rc-component/util, react-is, @rc-component/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 47787 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 62. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 446 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 9 errors. This does not affect the score. _Effort: medium._
  - `List.js:1`: '\_extends' is a function.
  - `List.js:64`: React Hook useMemo has unnecessary dependency: heights.id
  - `List.js:148`: React Hook useMemo has missing dependencies: 'heights', 'itemHeight', and 'getKey'
  - `List.js:182`: React Hook useMemo has unnecessary dependency: heightUpdatedMark
  - `List.js:196`: React Hook useLayoutEffect has missing dependencies: 'mergedData', 'heights', 'start', 'itemHeight', and 'getKey'
  - `List.js:294`: Redundant double negation
  - `List.js:364`: React Hook useLayoutEffect has missing dependencies: 'onRawWheel', and 'onFireFoxScroll'
  - `List.js:383`: React Hook useLayoutEffect has missing dependencies: 'keepInHorizontalRange', 'offsetLeft', and 'triggerScroll'
  - `List.js:422`: React Hook useLayoutEffect has a missing dependency: 'onVisibleChange'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 21 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: extraRender (slot). _Effort: large._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Filler"] --> c["List"]
  p1["ResizeObserver"] --> c
  p2["ScrollBar"] --> c
  c --> u0["RefOptionList"]
```

**Components built on List**

- [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md)

## Similarity

```mermaid
quadrantChart
    title List
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    List: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAnchor: [0.26, 0.40]
    InfiniteScroll: [0.26, 0.39]
    NotificationContainer: [0.26, 0.35]
    NScrollbar: [0.26, 0.34]
    Scrollbar: [0.26, 0.31]
    VirtualList: [0.26, 0.41]
    XScrollbar: [0.26, 0.31]
    ContextMenuTrigger: [0.21, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAnchor](../rhodist-pilot-naive-ui/naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only BaseAnchor can be hidden. Not found in either: what it is for. |
| [InfiniteScroll](../rhodist-pilot-naive-ui/naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only InfiniteScroll can be hidden. Not found in either: what it is for. |
| [NotificationContainer](../rhodist-pilot-naive-ui/naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only NotificationContainer can be hidden. Not found in either: what it is for. |
| [NScrollbar](../rhodist-pilot-naive-ui/naive-ui-nscrollbar.md) | naive-ui | Vue | 62.7 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only NScrollbar can be hidden. Not found in either: what it is for. |
| [Scrollbar](../rhodist-pilot-naive-ui/naive-ui-scrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only Scrollbar can be hidden. Not found in either: what it is for. |
| [VirtualList](../rhodist-pilot-naive-ui/naive-ui-virtuallist.md) | naive-ui | Vue | 67.2 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only VirtualList can be hidden. Not found in either: what it is for. |
| [XScrollbar](../rhodist-pilot-naive-ui/naive-ui-xscrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be pressed and appear only sometimes. | Only XScrollbar can be hidden. Not found in either: what it is for. |
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 75.1 | Both can react to hover, be pressed, appear only sometimes and show content. | Only this one can scroll. Only ContextMenuTrigger has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
