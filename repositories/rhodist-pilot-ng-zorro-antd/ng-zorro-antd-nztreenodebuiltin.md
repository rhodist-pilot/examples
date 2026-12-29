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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: icon, title, isLoading, isSelected, isDisabled, isMatched, isExpanded, isLeaf, isChecked, isHalfChecked, isDisableCheckbox, isSelectable, canHide, isStart, isEnd, nzTreeNode, nzShowLine, nzShowExpand, nzCheckable, nzAsyncData, nzHideUnMatched, nzNoAnimation, nzSelectMode, nzShowIcon, nzExpandedIcon, nzTreeTemplate, nzBeforeDrop, nzSearchValue, nzDraggable, onNzClick, onNzDblClick, onNzContextMenu, onNzCheckboxChange, onNzExpandChange, onNzOnDragStart, onNzOnDragEnter, onNzOnDragOver, onNzOnDragLeave, onNzOnDrop, onNzOnDragEnd. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 104.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 40 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: isLoading / isSelected / isDisabled / isMatched / isExpanded / isLeaf / isChecked / isHalfChecked / isDisableCheckbox / isSelectable. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzHideUnMatched, nzNoAnimation, nzSelectMode, nzShowIcon, nzSearchValue. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 372 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
