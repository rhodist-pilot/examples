---
component: NG-ZORRO/ng-zorro-antd#components/tree/tree-node.component.ts:NzTreeNodeBuiltin
name: NzTreeNodeBuiltin
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 61.53
dimensions:
  accessibility: 0.3333
  api-design: 0.7406
  code-quality: 0.8956
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.4811
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - pluralization
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree/tree.component.ts:NzTree
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination.component.ts:NzPagination
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: "775900524701"
---

# NzTreeNodeBuiltin

[← all components](../../README.md) · 61.5 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTreeNodeBuiltin
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTreeNodeBuiltin"]{0.333, 1.000, 0.741, 0.000, 0.569, 0.595, 0.896, 1.000, 0.000, 0.481, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 74% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 90% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 48%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 40 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, title, isLoading, isSelected, isDisabled, isMatched, isExpanded, isLeaf, isChecked, isHalfChecked, isDisableCheckbox, isSelectable, canHide, isStart, isEnd, nzTreeNode, nzShowLine, nzShowExpand, nzCheckable, nzAsyncData, nzHideUnMatched, nzNoAnimation, nzSelectMode, nzShowIcon, nzExpandedIcon, nzTreeTemplate, nzBeforeDrop, nzSearchValue, nzDraggable, onNzClick, onNzDblClick, onNzContextMenu, onNzCheckboxChange, onNzExpandChange, onNzOnDragStart, onNzOnDragEnter, onNzOnDragOver, onNzOnDragLeave, onNzOnDrop, onNzOnDragEnd. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 58% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 104267 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 3 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-tree-node
├─ nz-tree-indent
├─ nz-tree-node-switcher  when nzShowExpand is true
├─ nz-tree-node-checkbox  when nzCheckable is true
└─ nz-tree-node-title
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tree-node** — Rhodist could not tell what kind of element \<nz-tree-node> is.
- (~) **nz-tree-indent** — Rhodist could not tell what kind of element \<nz-tree-indent> is.
- (!) **nz-tree-node-switcher** — Interactive, with no accessible name.
- (!) **nz-tree-node-switcher** — Responds to pointer input but not to the keyboard.
- (~) **nz-tree-node-switcher** — Rhodist could not tell what kind of element \<nz-tree-node-switcher> is.
- (!) **nz-tree-node-checkbox** — Interactive, with no accessible name.
- (!) **nz-tree-node-checkbox** — Responds to pointer input but not to the keyboard.
- (~) **nz-tree-node-checkbox** — Rhodist could not tell what kind of element \<nz-tree-node-checkbox> is.
- (!) **nz-tree-node-title** — Responds to pointer input but not to the keyboard.
- (~) **nz-tree-node-title** — Rhodist could not tell what kind of element \<nz-tree-node-title> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTreeNodeBuiltin
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTreeNodeBuiltin: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTree: [0.82, 0.57]
    NzPagination: [0.23, 0.63]
    NzColorPicker: [0.18, 0.66]
    NzOptionItem: [0.14, 0.54]
    NzUpload: [0.14, 0.49]
    NzSlider: [0.10, 0.50]
    NzFloatButton: [0.08, 0.73]
    NzTransfer: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [NzTree](ng-zorro-antd-nztree.md) |
| 0.52 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.53 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.54 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.54 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.55 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.55 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.55 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.56 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.57 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.57 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.57 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.57 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.57 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.57 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.57 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.57 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.57 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.58 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.58 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.58 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.58 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.58 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.58 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.58 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.58 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.59 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.59 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.59 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.59 | 1 | [RefAutoComplete](../ant-design-ant-design/antd-refautocomplete.md) |
| 0.59 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.59 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.59 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.59 | 1 | [Anchor](../ant-design-ant-design/antd-anchor.md) |
| 0.59 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.59 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.60 | 1 | [NzThSelection](ng-zorro-antd-nzthselection.md) |
| 0.60 | 1 | [Form.ErrorList](../ant-design-ant-design/antd-form-errorlist.md) |
| 0.60 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.60 | 1 | [NzTable](ng-zorro-antd-nztable.md) |

## Where these numbers came from

- Source: `components/tree/tree-node.component.ts`
- Read on 2026-12-02
- Fingerprint `775900524701`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
