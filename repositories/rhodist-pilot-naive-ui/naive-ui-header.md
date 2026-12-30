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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: discrete. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 280.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 39.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 300.9 KB of code from outside its repository, mostly from lodash-es, vueuc, treemate. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 32 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 469 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Header.tsx:11`: Identifier 'Fragment' is imported but never used.

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
