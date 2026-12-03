---
component: react-component/tabs#es/TabNavList/index.js:TabNavList
name: TabNavList
repository: react-component/tabs
origin: installed
owner: yiminghe@gmail.com
ownerSource: manifest
version: 2.0.0
score: 60.46
dimensions:
  accessibility: 0.75
  api-design: 0.46
  code-quality: 0.6883
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.4524
  resilience: 0.1765
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - simple-functions
  - small-files
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/tabs#es/Tabs.js:Tabs
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - react-component/collapse#es/Panel.js:CollapsePanel
  - ant-design/x#es/think/Think.js:Think
  - ant-design/x#es/attachments/SilentUploader.js:SilentUploader
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c20c9788b43c
---

# TabNavList

[← all components](../../README.md) · 60.5 · react · react-component/tabs

**Author:** <yiminghe@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title TabNavList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TabNavList"]{0.750, 1.000, 0.460, 0.214, 0.000, 0.452, 0.688, 1.000, 1.000, 0.176, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 46%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 45%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 69%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 18%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, style, id, animated, activeKey, rtl, extra, editable, locale, tabPosition, tabBarGutter, children, onTabClick, onTabScroll, indicator, classNames, styles. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 62 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className, style, id, animated, activeKey, rtl, extra, editable, locale, tabPosition, tabBarGutter, children, onTabClick, onTabScroll, indicator, classNames, styles. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 18% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'style', 'id', 'animated', 'activeKey', 'extra', 'editable', 'tabPosition', 'tabBarGutter', 'children', 'onTabClick', 'onTabScroll', 'indicator', 'classNames', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| File size | Code Quality | 63% | The component is small enough to read in one sitting. | The component is 522 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 10% | Fix the 6 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 28% | The component delivers 257.1 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/menu, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

6 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/TabNavList/index.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/TabNavList/index.js:455` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'updateTabSizes' |
| `es/TabNavList/index.js:456` | `react/exhaustive-deps` | error | React Hook useEffect has a complex expression in the dependency array. |
| `es/TabNavList/index.js:494` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'scrollToTab' |
| `es/TabNavList/index.js:495` | `react/exhaustive-deps` | error | React Hook useEffect has a complex expression in the dependency array. |
| `es/TabNavList/index.js:495` | `react/exhaustive-deps` | error | React Hook useEffect has a complex expression in the dependency array. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ResizeObserver
└─ div                       onKeyDown  ·  role="tablist"  ·  aria-orientation="(dynamic)"
   ├─ ExtraContent
   ├─ ResizeObserver
   │  └─ div
   │     └─ ResizeObserver
   │        └─ div           text from prop
   │           ├─ AddButton
   │           └─ div
   ├─ OperationNode
   └─ ExtraContent
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [AddButton](rc-component-tabs-addbutton.md) | `./AddButton` | 62.3 |
| [ExtraContent](rc-component-tabs-extracontent.md) | `./ExtraContent` | 59.0 |
| [OperationNode](rc-component-tabs-operationnode.md) | `./OperationNode` | 66.5 |
| ResizeObserver | `@rc-component/resize-observer` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TabNavList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabNavList: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.61]
    FixedHolder: [0.22, 0.48]
    CollapsePanel: [0.09, 0.54]
    Think: [0.09, 0.44]
    SilentUploader: [0.09, 0.51]
    Dialog.CloseButton +1 tied: [0.09, 0.90]
    Welcome: [0.08, 0.57]
    VirtualListWithRef: [0.08, 0.39]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Tabs](rc-component-tabs-tabs.md) |
| 0.37 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.39 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.39 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.39 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.39 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.39 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.39 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.39 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.39 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.39 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.39 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.39 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.39 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.39 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.39 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.39 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.40 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.40 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.40 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.40 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.40 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.41 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.41 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.41 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.41 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.41 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.41 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.41 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.41 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.41 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.41 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.42 | 1 | [Panel](../react-component-dialog/rc-component-dialog-panel.md) |
| 0.42 | 1 | [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) |
| 0.42 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.42 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.42 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/TabNavList/index.js`
- Read on 2026-12-02
- Fingerprint `c20c9788b43c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
