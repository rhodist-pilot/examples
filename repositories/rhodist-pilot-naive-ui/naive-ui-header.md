---
name: Header
repository: rhodist-pilot/naive-ui
source: src/data-table/src/TableParts/Header.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.3
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - simple functions
  - small files
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Header

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Header
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Header"]{1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 0.7031, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: discrete. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 280461 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 38976 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 300.9 KB of code from outside its repository, most of it from lodash-es, vueuc, treemate. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 32. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 469 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Header.tsx:11`: Identifier 'Fragment' is imported but never used.

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["VVirtualList"] --> c["Header"]
  c --> u0["Body"]
  c --> u1["MainTable"]
```

**Components built on Header**

- [Body](naive-ui-body.md)
- [MainTable](naive-ui-maintable.md)

## Similarity

```mermaid
quadrantChart
    title Header
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Header: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableInnerScroll: [0.37, 0.43]
    ForwardBubbleList: [0.29, 0.46]
    CalendarGridBody: [0.27, 0.35]
    CalendarGridHead: [0.27, 0.35]
    NzTfootSummary: [0.27, 0.61]
    ListyWithForwardRef: [0.25, 0.45]
    RawListWithRef: [0.25, 0.52]
    VirtualList: [0.25, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTableInnerScroll](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztableinnerscroll.md) | ng-zorro-antd | Angular | 65.0 | Both can scroll and appear only sometimes, and have a row group in a table and a table. | Only this one has a row in a row group. Not found in NzTableInnerScroll: what it is for. |
| [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) | @ant-design/x | React | 67.2 | Both can scroll, appear only sometimes and show content. | Only this one has a row group in a table and a row in a row group. Not found in ForwardBubbleList: what it is for. |
| [CalendarGridBody](../rhodist-pilot-bits-ui/bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both can appear only sometimes and show content, and have a row group. | Only this one can scroll, and has a row group in a table and a row in a row group. Only CalendarGridBody has room for content in a row group. |
| [CalendarGridHead](../rhodist-pilot-bits-ui/bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both can appear only sometimes and show content, and have a row group. | Only this one can scroll, and has a row group in a table and a row in a row group. Only CalendarGridHead has room for content in a row group. |
| [NzTfootSummary](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both are row groups. Both can appear only sometimes and show content, and have a row group. | Only this one can scroll, and has a row group in a table and a row in a row group. Only NzTfootSummary has room for content in a row group. |
| [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) | @rc-component/listy | React | 66.4 | Both can scroll, appear only sometimes and show content. | Only this one has a row group in a table and a row in a row group. Not found in ListyWithForwardRef: what it is for. |
| [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) | @rc-component/listy | React | 70.5 | Both can scroll, appear only sometimes and show content. | Only this one has a row group in a table and a row in a row group. Not found in RawListWithRef: what it is for. |
| [VirtualList](../vueuc/vueuc-virtuallist.md) | vueuc | Vue | 62.5 | Both can scroll, appear only sometimes and show content. | Only this one has a row group in a table and a row in a row group. Not found in VirtualList: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
