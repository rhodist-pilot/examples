---
component: react-component/virtual-list#es/ScrollBar.js:ScrollBar
name: ScrollBar
repository: react-component/virtual-list
origin: installed
owner: smith3816@gmail.com
ownerSource: manifest
version: 1.6.1
score: 56.22
dimensions:
  accessibility: null
  api-design: 0.54
  code-quality: 0.775
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.5952
  resilience: 0.0769
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/listy#es/RawList/index.js:RawListWithRef
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - react-component/table#es/stickyScrollBar.js:StickyScrollBar
  - react-component/listy#es/VirtualList/index.js:VirtualListWithRef
  - react-component/listy#es/GroupHeader.js:GroupHeaderWithRef
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: efc523c8c3bf
---

# ScrollBar

[← all components](../../README.md) · 56.2 · react · react-component/virtual-list

**Author:** <smith3816@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ScrollBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ScrollBar"]{1.000, 0.540, 0.214, 0.000, 0.595, 0.775, 1.000, 0.077, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 54%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 78% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 8%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rtl, scrollOffset, scrollRange, onStartMove, onStopMove, onScroll, horizontal, spinSize, containerSize, style, thumbStyle, showScrollBar. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, rtl, scrollOffset, scrollRange, onStartMove, onStopMove, onScroll, horizontal, spinSize, containerSize, style, thumbStyle, showScrollBar. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 8% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'rtl', 'scrollOffset', 'scrollRange', 'onStartMove', 'onStopMove', 'onScroll', 'spinSize', 'containerSize', 'style', 'thumbStyle', 'showScrollBar', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 10% | No function in the component is too complex to follow. | The most complex function scores 28 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/ScrollBar.js:169` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'horizontal', 'containerSize', 'onStopMove', 'isLTR', and 'onScroll' |
| `es/ScrollBar.js:212` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'delayHidden' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [List](rc-component-virtual-list-list.md) | 63.6 |

## How it compares

```mermaid
quadrantChart
    title ScrollBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollBar: [0.93, 0.50] radius: 8, color: #1a7f37
    RawListWithRef: [0.82, 0.79]
    FixedHolder: [0.37, 0.70]
    StickyScrollBar: [0.35, 0.25]
    VirtualListWithRef: [0.29, 0.42]
    GroupHeaderWithRef: [0.22, 0.73]
    ForwardBubbleList: [0.13, 0.76]
    PtgCircle: [0.13, 0.82]
    Handles: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.29 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.29 | 1 | [StickyScrollBar](../react-component-table/rc-component-table-stickyscrollbar.md) |
| 0.30 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.31 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.32 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.32 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.33 | 1 | [Handles](../react-component-slider/rc-component-slider-handles.md) |
| 0.33 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.33 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.33 | 1 | [Content · @rc-component/notification](../react-component-notification/rc-component-notification-content.md) |
| 0.34 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.34 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.34 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.34 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.34 | 1 | [Filler](rc-component-virtual-list-filler.md) |
| 0.34 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.35 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.35 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.35 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.35 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.35 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.35 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.35 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.35 | 1 | [List](rc-component-virtual-list-list.md) |
| 0.35 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.35 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.35 | 1 | [ColorPickerSwatches](../tusen-ai-naive-ui/naive-ui-colorpickerswatches.md) |
| 0.36 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.36 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.36 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.36 | 1 | [ResponseGrid](../react-component-table/rc-component-table-responsegrid.md) |
| 0.36 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.36 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.36 | 1 | [Handle](../react-component-slider/rc-component-slider-handle.md) |
| 0.37 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.37 | 1 | [Bubble](../ant-design-x/ant-design-x-bubble.md) |
| 0.37 | 1 | [Pallete](../tusen-ai-naive-ui/naive-ui-pallete.md) |
| 0.37 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.37 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |

## Where these numbers came from

- Source: `es/ScrollBar.js`
- Read on 2026-12-02
- Fingerprint `efc523c8c3bf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
