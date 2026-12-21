---
name: NzTreeNodeBuiltin
repository: rhodist-pilot/ng-zorro-antd
source: components/tree/tree-node.component.ts
framework: Angular
written or installed: written
owner: "@simplejason"
score: 61.54
findings:
  - accessibility tests
  - boolean input hygiene
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - loading state handling
  - null tolerance
  - pluralization
  - semantic elements
  - small files
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzTreeNodeBuiltin

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzTreeNodeBuiltin
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTreeNodeBuiltin"]{0.3333, 1.0000, 0.7406, 0.0000, 0.5692, 0.5952, 0.8967, 1.0000, 0.0000, 0.4811, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, title, isLoading, isSelected, isDisabled, isMatched, isExpanded, isLeaf, isChecked, isHalfChecked, isDisableCheckbox, isSelectable, canHide, isStart, isEnd, nzTreeNode, nzShowLine, nzShowExpand, nzCheckable, nzAsyncData, nzHideUnMatched, nzNoAnimation, nzSelectMode, nzShowIcon, nzExpandedIcon, nzTreeTemplate, nzBeforeDrop, nzSearchValue, nzDraggable, onNzClick, onNzDblClick, onNzContextMenu, onNzCheckboxChange, onNzExpandChange, onNzOnDragStart, onNzOnDragEnter, onNzOnDragOver, onNzOnDragLeave, onNzOnDrop, onNzOnDragEnd. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 104267 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15558 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: isLoading / isSelected / isDisabled / isMatched / isExpanded / isLeaf / isChecked / isHalfChecked / isDisableCheckbox / isSelectable. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzHideUnMatched, nzNoAnimation, nzSelectMode, nzShowIcon, nzSearchValue. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 372 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["nz-tree-indent"] --> c["NzTreeNodeBuiltin"]
  p1["nz-tree-node-checkbox"] --> c
  p2["nz-tree-node-switcher"] --> c
  p3["nz-tree-node-title"] --> c
  c --> u0["NzTree"]
```

**Components built on NzTreeNodeBuiltin**

- [NzTree](ng-zorro-antd-nztree.md)

## Similarity

```mermaid
quadrantChart
    title NzTreeNodeBuiltin
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzTreeNodeBuiltin: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTree: [0.38, 0.54]
    UploadTrigger: [0.27, 0.64]
    TreeNodeContent: [0.25, 0.55]
    ComponentPreview: [0.25, 0.47]
    SortButton: [0.25, 0.48]
    TreeNodeSwitcher: [0.25, 0.58]
    Home: [0.24, 0.31]
    Chip: [0.24, 0.82]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTree](ng-zorro-antd-nztree.md) | ng-zorro-antd | Angular | 63.9 | Both can take drag and drop, be hidden and carry a label, and have text that can show content. | Not found in this one: what it is for. |
| [UploadTrigger](../rhodist-pilot-naive-ui/naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, be hidden and carry a label, and have text that can show content. | Only UploadTrigger has text that can be disabled and be hidden, and has an icon that can draw a picture. Not found in either: what it is for. |
| [TreeNodeContent](../rhodist-pilot-naive-ui/naive-ui-treenodecontent.md) | naive-ui | Vue | 64.6 | Both can take drag and drop, be pressed and appear only sometimes, and have text. | Only this one can be hidden and carry a label, and has text that can show content. Not found in this one: what it is for. |
| [ComponentPreview](../rhodist-pilot-bits-ui/docs-componentpreview.md) | docs | Svelte | 59.5 | Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only ComponentPreview has an icon that can be hidden and draw a picture. Not found in either: what it is for. |
| [SortButton](../rhodist-pilot-naive-ui/naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only SortButton has text that can be disabled and be hidden, and has an icon that can draw a picture. Not found in this one: what it is for. |
| [TreeNodeSwitcher](../rhodist-pilot-naive-ui/naive-ui-treenodeswitcher.md) | naive-ui | Vue | 66.5 | Both can be hidden, carry a label and be pressed, and have text that can show content. | Only this one can take drag and drop. Only TreeNodeSwitcher has text that can be disabled and be hidden, and has an icon that can draw a picture. Not found in this one: what it is for. |
| [Home](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-popover-popover-home.md) | playground-react | React | 50.0 | Both can carry a label, be pressed and appear only sometimes, and have text that can show content. | Only this one can take drag and drop and be hidden. Only Home has an icon that can draw a picture. Not found in either: what it is for. |
| [Chip](../rhodist-pilot-known-components/fixture-feature-npm-peers-chip.md) | @fixture/feature-npm-peers | React | 80.5 | Both can carry a label, be pressed and appear only sometimes, and have text that can show content. | Only this one can take drag and drop and be hidden. Only Chip has a button that can respond to keys. Not found in this one: what it is for. |
