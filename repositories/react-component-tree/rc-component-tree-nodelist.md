---
name: NodeList
repository: react-component/tree
source: es/NodeList.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 70.2
findings:
  - component description
  - composed content
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - tree shakability
very similar components: none
component version: 1.5.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NodeList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NodeList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NodeList"]{1.0000, 1.0000, 0.7143, 0.0000, 0.5952, 0.9750, 1.0000, 0.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, style, data, motion, focusable, activeItem, tabIndex, checkable, selectable, disabled, expandedKeys, selectedKeys, checkedKeys, loadedKeys, loadingKeys, halfCheckedKeys, keyEntities, dragging, dragOverNodeKey, dropPosition, height, itemHeight, virtual, scrollWidth, onKeyDown, onFocus, onBlur, onMouseDown, onContextMenu, onScroll, onActiveChange, onListChangeStart, onListChangeEnd. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 133.1 KB of code from outside its repository, most of it from @rc-component/virtual-list, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 33 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 5 errors. This does not affect the score. _Effort: medium._
  - `NodeList.js:1`: '\_extends' is a function.
  - `NodeList.js:55`: Variable 'selectable' is declared but never used. Unused variables should start with a '\_'.
  - `NodeList.js:56`: Variable 'checkable' is declared but never used. Unused variables should start with a '\_'.
  - `NodeList.js:126`: React Hook useLayoutEffect has missing dependencies: 'itemHeight', 'height', 'prevData', 'prevExpandedKeys', and 'virtual'
  - `NodeList.js:153`: React Hook useEffect has a missing dependency: 'onMotionEnd'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["MotionTreeNode"] --> c["NodeList"]
  p1["VirtualList"] --> c
  c --> u0["Tree"]
```

**Components built on NodeList**

- [Tree](rc-component-tree-tree.md)

## Similarity

```mermaid
quadrantChart
    title NodeList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NodeList: [0.93, 0.50] radius: 8, color: #1a7f37
    Tree: [0.73, 0.32]
    DateRangeFieldDemo: [0.52, 0.33]
    DateRangePickerDemo: [0.52, 0.31]
    Folder: [0.52, 0.40]
    NzSplitter: [0.52, 0.52]
    ScrollAreaCorner: [0.52, 0.82]
    SelectArrow: [0.52, 0.72]
    Skeleton.Line: [0.52, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tree](rc-component-tree-tree.md) | @rc-component/tree | React | 59.6 | Both are trees. Both can be hidden, appear only sometimes and show content, and have a tree. | — |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in DateRangeFieldDemo: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in DateRangePickerDemo: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in Folder: what it is for and what it is made of. |
| [NzSplitter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsplitter.md) | ng-zorro-antd | Angular | 71.3 | Both can be hidden, appear only sometimes and show content. | Not found in NzSplitter: what it is for and what it is made of. |
| [ScrollAreaCorner](../mui-base-ui/base-ui-react-scrollareacorner.md) | @base-ui/react | React | 89.2 | Both can be hidden, appear only sometimes and show content. | Not found in ScrollAreaCorner: what it is for and what it is made of. |
| [SelectArrow](../mui-base-ui/base-ui-react-selectarrow.md) | @base-ui/react | React | 83.7 | Both can be hidden, appear only sometimes and show content. | Not found in SelectArrow: what it is for and what it is made of. |
| [Skeleton.Line](../rhodist-pilot-spark-web/spark-ui-components-skeleton-line.md) | @spark-ui/components | React | 74.9 | Both can be hidden, appear only sometimes and show content. | Not found in Skeleton.Line: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
