---
name: Tree
repository: react-component/tree
source: es/Tree.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 59.57
findings:
  - component description
  - composed content
  - element access
  - error containment
  - few runtime dependencies
  - few todos
  - input documentation
  - loading state handling
  - required input defaults
  - simple functions
  - small files
  - ssr compatibility
  - style overrides
  - tree shakability
  - typed inputs
very similar components: none
component version: 1.5.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Tree

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tree
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Tree"]{1.0000, 0.4000, 0.0000, 0.5952, 0.5667, 1.0000, 0.4000, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: key, loadedKeys, loadingKeys, key, key. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: key, loadedKeys, loadingKeys, key, key. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'key', 'key', 'key', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 50. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1182 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Tree.js:1`: '\_extends' is a function.

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 83674 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11647 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 133.3 KB of code from outside its repository, most of it from @rc-component/virtual-list, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NodeList"] --> c["Tree"]
  p1["TreeContext.Provider"] --> c
  c --> u0["RefOptionList"]
```

**Components built on Tree**

- [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md)

## Similarity

```mermaid
quadrantChart
    title Tree
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tree: [0.93, 0.50] radius: 8, color: #1a7f37
    NodeList: [0.73, 0.68]
    DateRangeFieldDemo: [0.52, 0.50]
    DateRangePickerDemo: [0.52, 0.49]
    Folder: [0.52, 0.58]
    NzSplitter: [0.52, 0.70]
    ScrollAreaCorner: [0.52, 0.97]
    SelectArrow: [0.52, 0.90]
    Skeleton.Line: [0.52, 0.75]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NodeList](rc-component-tree-nodelist.md) | @rc-component/tree | React | 70.2 | Both are trees. Both can be hidden, appear only sometimes and show content, and have a tree. | — |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in DateRangeFieldDemo: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in DateRangePickerDemo: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in Folder: what it is for and what it is made of. |
| [NzSplitter](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsplitter.md) | ng-zorro-antd | Angular | 71.3 | Both can be hidden, appear only sometimes and show content. | Not found in NzSplitter: what it is for and what it is made of. |
| [ScrollAreaCorner](../mui-base-ui/base-ui-react-scrollareacorner.md) | @base-ui/react | React | 89.2 | Both can be hidden, appear only sometimes and show content. | Not found in ScrollAreaCorner: what it is for and what it is made of. |
| [SelectArrow](../mui-base-ui/base-ui-react-selectarrow.md) | @base-ui/react | React | 83.7 | Both can be hidden, appear only sometimes and show content. | Not found in SelectArrow: what it is for and what it is made of. |
| [Skeleton.Line](../rhodist-pilot-spark-web/spark-ui-components-skeleton-line.md) | @spark-ui/components | React | 74.9 | Both can be hidden, appear only sometimes and show content. | Not found in Skeleton.Line: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
