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
rhodist version: source-253f0ffe9790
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: key, loadedKeys, loadingKeys, key, key. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: key, loadedKeys, loadingKeys, key, key. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: key, key, key. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 50 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1182 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Tree.js:1`: '\_extends' is a function.

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 83.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 133.3 KB of code from outside its repository, mostly from @rc-component/virtual-list, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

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
    SelectArrow: [0.52, 0.92]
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
| [ScrollAreaCorner](../mui-base-ui/base-ui-react-scrollareacorner.md) | @base-ui/react | React | 90.1 | Both can be hidden, appear only sometimes and show content. | Not found in ScrollAreaCorner: what it is for and what it is made of. |
| [SelectArrow](../mui-base-ui/base-ui-react-selectarrow.md) | @base-ui/react | React | 84.6 | Both can be hidden, appear only sometimes and show content. | Not found in SelectArrow: what it is for and what it is made of. |
| [Skeleton.Line](../rhodist-pilot-spark-web/spark-ui-components-skeleton-line.md) | @spark-ui/components | React | 74.9 | Both can be hidden, appear only sometimes and show content. | Not found in Skeleton.Line: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
