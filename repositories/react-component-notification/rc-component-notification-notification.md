---
component: react-component/notification#es/Notification.js:Notification
name: Notification
repository: react-component/notification
origin: installed
owner: yiminghe@gmail.com, skyking_H@hotmail.com, hust2012jiangkai@gmail.com
ownerSource: manifest
version: 2.1.1
score: 70.3
dimensions:
  accessibility: 0.9211
  api-design: 0.5
  code-quality: 0.775
  composition: 0.75
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 0.6667
  resilience: 0.8182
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
  - semantic-elements
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
similar:
  - ant-design/x#es/thought-chain/Item.js:ThoughtChain.Item
  - ant-design/ant-design-icons#es/components/AntdIcon.js:Icon
  - ant-design/ant-design-icons#es/components/AntdIconLight.js:Icon
  - react-component/drawer#es/DrawerPopup.js:RefDrawerPopup
  - ant-design/x#es/think/Think.js:Think
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: a2f1233dbfe2
---

# Notification

[← all components](../../README.md) · 70.3 · react · react-component/notification

**Authors:** <yiminghe@gmail.com>, <skyking_H@hotmail.com>, <hust2012jiangkai@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Notification
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Notification"]{0.921, 1.000, 0.500, 0.500, 0.000, 0.667, 0.775, 1.000, 1.000, 0.818, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 92% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 5 of 6 | 78% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 82% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, classNames, styles, components, title, description, icon, actions, role, closable, offset, notificationIndex, stackInThreshold, props, duration, showProgress, hovering, pauseOnHover, onClick, onMouseEnter, onMouseLeave, onClose. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, style, classNames, styles, components, title, description, icon, actions, role, closable, offset, notificationIndex, stackInThreshold, props, duration, showProgress, hovering, pauseOnHover, onClick, onMouseEnter, onMouseLeave, onClose. |
| Complexity | Code Quality | 10% | No function in the component is too complex to follow. | The most complex function scores 28 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 45% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'title', 'description', 'icon', 'actions', 'closable', 'stackInThreshold', 'props', 'showProgress', 'onClick', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Notification.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 2 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div          text from prop  ·  role="(dynamic)"
├─ button    name "Close"  ·  text from prop  ·  when mergedClosable is true  ·  aria-label="Close"
└─ Progress  when showProgress is true and duration is a number and duration is greater than 0
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Notification
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Notification: [0.93, 0.50] radius: 8, color: #1a7f37
    ThoughtChain.Item: [0.82, 0.27]
    Icon · ant-design/icons +1 tied: [0.39, 0.36]
    RefDrawerPopup: [0.15, 0.29]
    Think: [0.11, 0.29]
    MiniMapNode: [0.10, 0.10]
    BackTop: [0.09, 0.36]
    MiniMap: [0.08, 0.26]
    RawListWithRef: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.38 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.42 | 1 | [RefDrawerPopup](../react-component-drawer/rc-component-drawer-refdrawerpopup.md) |
| 0.42 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.43 | 1 | [MiniMapNode](../xyflow-xyflow/xyflow-react-minimapnode.md) |
| 0.43 | 1 | [BackTop](../ant-design-ant-design/antd-components-back-top-index-backtop.md) |
| 0.43 | 1 | [MiniMap](../xyflow-xyflow/xyflow-react-minimap.md) |
| 0.43 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.43 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.43 | 1 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) |
| 0.43 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.43 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.44 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.44 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.44 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.45 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.45 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.45 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.45 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.45 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.45 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.46 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.46 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.46 | 1 | [NzRateItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzrateitem.md) |
| 0.46 | 1 | [IconButton · spark](../leboncoin-spark-android/spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.46 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.46 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.46 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.46 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.46 | 1 | [IconButton · spark](../leboncoin-spark-android/spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.46 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.47 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.47 | 1 | [Handle](../xyflow-xyflow/xyflow-react-handle.md) |
| 0.47 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.47 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.47 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.47 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.47 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Notification.js`
- Read on 2026-12-02
- Fingerprint `a2f1233dbfe2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
