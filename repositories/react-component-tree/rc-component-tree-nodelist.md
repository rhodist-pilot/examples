---
component: react-component/tree#es/NodeList.js:NodeList
name: NodeList
repository: react-component/tree
origin: installed
owner: smith3816@gmail.com
ownerSource: manifest
version: 1.5.3
score: 61
dimensions:
  accessibility: 1
  api-design: 0.4
  code-quality: 0.975
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.5952
  resilience: 0.1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - test-existence
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/slider#es/Handles/index.js:Handles
  - react-component/virtual-list#es/ScrollBar.js:ScrollBar
  - tusen-ai/naive-ui#src/_internal/focus-detector/src/FocusDetector.tsx:FocusDetector
  - mui/base-ui#slider/thumb/SliderThumb.mjs:SliderThumb
  - react-component/listy#es/RawList/index.js:RawListWithRef
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 9d81d0283ec1
---

# NodeList

[← all components](../../README.md) · 61.0 · react · react-component/tree

**Author:** <smith3816@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NodeList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["NodeList"]{1.000, 1.000, 0.400, 0.214, 0.000, 0.595, 0.975, 1.000, 0.000, 0.100, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 10%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 30 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, data, selectable, checkable, expandedKeys, selectedKeys, checkedKeys, loadedKeys, loadingKeys, halfCheckedKeys, keyEntities, disabled, dragging, dragOverNodeKey, dropPosition, motion, height, itemHeight, virtual, scrollWidth, focusable, activeItem, tabIndex, onKeyDown, onFocus, onBlur, onMouseDown, onActiveChange, onListChangeStart, onListChangeEnd. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, data, selectable, checkable, expandedKeys, selectedKeys, checkedKeys, loadedKeys, loadingKeys, halfCheckedKeys, keyEntities, disabled, dragging, dragOverNodeKey, dropPosition, motion, height, itemHeight, virtual, scrollWidth, focusable, activeItem, tabIndex, onKeyDown, onFocus, onBlur, onMouseDown, onActiveChange, onListChangeStart, onListChangeEnd. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 10% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'data', 'selectable', 'checkable', 'expandedKeys', 'selectedKeys', 'checkedKeys', 'loadedKeys', 'loadingKeys', 'halfCheckedKeys', 'keyEntities', 'disabled', 'dragOverNodeKey', 'dropPosition', 'height', 'itemHeight', 'virtual', 'scrollWidth', 'focusable', 'tabIndex', 'onKeyDown', 'onFocus', 'onBlur', 'onMouseDown', 'onActiveChange', 'onListChangeStart', 'onListChangeEnd', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 25% | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 43% | The component delivers 133.1 KB of code from outside its repository, most of it from @rc-component/virtual-list, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

5 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/NodeList.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/NodeList.js:55` | `no-unused-vars` | error | Variable 'selectable' is declared but never used. Unused variables should start with a '_'. |
| `es/NodeList.js:56` | `no-unused-vars` | error | Variable 'checkable' is declared but never used. Unused variables should start with a '_'. |
| `es/NodeList.js:126` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'itemHeight', 'height', 'prevData', 'prevExpandedKeys', and 'virtual' |
| `es/NodeList.js:153` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'onMotionEnd' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ div          aria-hidden="true"
│  └─ div
│     └─ div
└─ VirtualList  text from computed  ·  onKeyDown onFocus onBlur  ·  role="tree"  ·  aria-activedescendant="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [VirtualList](../tusen-ai-naive-ui/naive-ui-virtuallist.md) | `@rc-component/virtual-list` | 63.8 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Tree](rc-component-tree-tree.md) | 56.1 |

## How it compares

```mermaid
quadrantChart
    title NodeList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NodeList: [0.93, 0.50] radius: 8, color: #1a7f37
    Handles: [0.82, 0.69]
    ScrollBar: [0.52, 0.10]
    FocusDetector: [0.47, 0.48]
    SliderThumb: [0.40, 0.54]
    RawListWithRef: [0.37, 0.53]
    FixedHolder: [0.31, 0.39]
    Filler: [0.12, 0.48]
    PtgCircle: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [Handles](../react-component-slider/rc-component-slider-handles.md) |
| 0.46 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.46 | 1 | [FocusDetector](../tusen-ai-naive-ui/naive-ui-focusdetector.md) |
| 0.47 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.47 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.47 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.48 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.48 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.48 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.48 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.48 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.48 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.49 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.49 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.49 | 1 | [FocusTrap](../tailwindlabs-headlessui/headlessui-react-focustrap.md) |
| 0.49 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.49 | 1 | [StickyScrollBar](../react-component-table/rc-component-table-stickyscrollbar.md) |
| 0.49 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.49 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.50 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.50 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.50 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.50 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.50 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.50 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.50 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.50 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.50 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.50 | 1 | [ColorPickerSwatches](../tusen-ai-naive-ui/naive-ui-colorpickerswatches.md) |
| 0.50 | 1 | [Pallete](../tusen-ai-naive-ui/naive-ui-pallete.md) |
| 0.50 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.50 | 1 | [Panel](../react-component-dialog/rc-component-dialog-panel.md) |
| 0.50 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.50 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.50 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.51 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.51 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.51 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.51 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.51 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |

## Where these numbers came from

- Source: `es/NodeList.js`
- Read on 2026-12-02
- Fingerprint `9d81d0283ec1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
