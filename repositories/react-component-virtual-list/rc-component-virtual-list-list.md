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
rhodist version: source-253f0ffe9790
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, children, data, height, itemHeight, itemKey, component, direction, styles, showScrollBar, onScroll, ref, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 47.5 KB of code from outside its repository, mostly from @rc-component/util, react-is, @rc-component/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 47.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 62 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 446 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 9 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `List.js:1`: '\_extends' is a function.
  - `List.js:64`: React Hook useMemo has unnecessary dependency: heights.id
  - `List.js:148`: React Hook useMemo has missing dependencies: 'heights', 'itemHeight', and 'getKey'
  - `List.js:182`: React Hook useMemo has unnecessary dependency: heightUpdatedMark
  - `List.js:196`: React Hook useLayoutEffect has missing dependencies: 'mergedData', 'heights', 'start', 'itemHeight', and 'getKey'
  - `List.js:294`: Redundant double negation
  - `List.js:364`: React Hook useLayoutEffect has missing dependencies: 'onRawWheel', and 'onFireFoxScroll'
  - `List.js:383`: React Hook useLayoutEffect has missing dependencies: 'keepInHorizontalRange', 'offsetLeft', and 'triggerScroll'
  - `List.js:422`: React Hook useLayoutEffect has a missing dependency: 'onVisibleChange'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 21 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: extraRender (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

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
    ContextMenuTrigger: [0.21, 0.56]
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
| [ContextMenuTrigger](../rhodist-pilot-primitives/radix-ui-react-context-menu-contextmenutrigger.md) | @radix-ui/react-context-menu | React | 76.0 | Both can react to hover, be pressed, appear only sometimes and show content. | Only this one can scroll. Only ContextMenuTrigger has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
