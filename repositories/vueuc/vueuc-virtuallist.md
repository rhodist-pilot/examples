---
name: VirtualList
repository: vueuc
source: es/virtual-list/src/VirtualList.js
framework: Vue
written or installed: installed
author: 07akioni
score: 62.5
findings:
  - component description
  - controlled uncontrolled support
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
very similar components: none
component version: 0.4.66
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# VirtualList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title VirtualList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["VirtualList"]{1.0000, 0.8083, 0.0000, 0.7143, 0.7028, 1.0000, 0.0000, 0.4445, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: showScrollbar, columns, renderCol, renderItemWithCols, items, itemSize, itemResizable, itemsStyle, visibleItemsTag, visibleItemsProps, ignoreItemResize, onScroll, onWheel, onResize, defaultScrollKey, defaultScrollIndex, keyField, paddingTop, paddingBottom. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 71. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 470 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `VirtualList.js:310`: Expected expression to be used
  - `VirtualList.js:317`: Expected expression to be used
  - `VirtualList.js:388`: Duplicate key 'itemsStyle'. May cause name collision in script or template tag.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 40.7 KB of code from outside its repository, most of it from @juggle/resize-observer, css-render, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 19 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["VResizeObserver"] --> c["VirtualList · vueuc"]
  c --> u0["Body"]
  c --> u1["CascaderSubmenu"]
  c --> u2["Header"]
  c --> u3["Month"]
  c --> u4["Monthrange"]
  c --> u5["SelectMenu"]
  c --> u6["TransferList · naive-ui"]
  c --> u7["TransferList · naive-ui"]
  c --> u8["Tree"]
  c --> u9["VirtualList · naive-ui"]
```

**Components built on VirtualList**

- [Body](../rhodist-pilot-naive-ui/naive-ui-body.md)
- [CascaderSubmenu](../rhodist-pilot-naive-ui/naive-ui-cascadersubmenu.md)
- [Header](../rhodist-pilot-naive-ui/naive-ui-header.md)
- [Month](../rhodist-pilot-naive-ui/naive-ui-month.md)
- [Monthrange](../rhodist-pilot-naive-ui/naive-ui-monthrange.md)
- [SelectMenu](../rhodist-pilot-naive-ui/naive-ui-selectmenu.md)
- [TransferList · naive-ui](../rhodist-pilot-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md)
- [TransferList · naive-ui](../rhodist-pilot-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md)
- [Tree](../rhodist-pilot-naive-ui/naive-ui-tree.md)
- [VirtualList · naive-ui](../rhodist-pilot-naive-ui/naive-ui-virtuallist.md)

## Similarity

```mermaid
quadrantChart
    title VirtualList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    VirtualList: [0.93, 0.50] radius: 8, color: #1a7f37
    ForwardBubbleList: [0.29, 0.58]
    NzTableInnerScroll: [0.29, 0.54]
    Header: [0.25, 0.61]
    ListyWithForwardRef: [0.25, 0.56]
    RawListWithRef: [0.25, 0.63]
    PrimaryScrollableTabRow: [0.23, 0.67]
    ScrollableTabRowImpl: [0.23, 0.52]
    SecondaryScrollableTabRow: [0.23, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [NzTableInnerScroll](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerscroll.md) | ng-zorro-antd | Angular | 65.0 | Both can scroll, appear only sometimes and show content. | Only NzTableInnerScroll has a row group in a table. Not found in either: what it is for. |
| [Header](../rhodist-pilot-naive-ui/naive-ui-header.md) | naive-ui | Vue | 69.3 | Both can scroll, appear only sometimes and show content. | Only Header has a row group in a table and a row in a row group. Not found in this one: what it is for. |
| [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) | @rc-component/listy | React | 66.4 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) | @rc-component/listy | React | 70.5 | Both can scroll, appear only sometimes and show content. | Not found in either: what it is for. |
| [PrimaryScrollableTabRow](../compose-material3/material3-primaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [ScrollableTabRowImpl](../compose-material3/material3-scrollabletabrowimpl.md) | material3 | Jetpack Compose | 63.7 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SecondaryScrollableTabRow](../compose-material3/material3-secondaryscrollabletabrow.md) | material3 | Jetpack Compose | 72.9 | Both can scroll and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
