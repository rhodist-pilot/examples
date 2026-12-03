---
component: react-component/dialog#es/Dialog/Content/Panel.js:Panel
name: Panel
repository: react-component/dialog
origin: installed
owner: yiminghe@gmail.com
ownerSource: manifest
version: 1.10.0
score: 58.1
dimensions:
  accessibility: 0.7059
  api-design: 0.4
  code-quality: 0.925
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.5952
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - focus-management
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - test-existence
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/listy#es/VirtualList/index.js:VirtualListWithRef
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - react-component/dialog#es/Dialog/Content/index.js:Content
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - react-component/tabs#es/TabNavList/index.js:TabNavList
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7847545db6c2
---

# Panel

[← all components](../../README.md) · 58.1 · react · react-component/dialog

**Author:** <yiminghe@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Panel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Panel"]{0.706, 1.000, 0.400, 0.214, 0.000, 0.595, 0.925, 1.000, 0.000, 0.250, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 6 · 1 could not be checked | 71%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 93% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, title, ariaId, footer, closable, closeIcon, onClose, children, bodyStyle, bodyProps, modalRender, onMouseDown, onMouseUp, holderRef, visible, forceRender, width, height, classNames, styles, isFixedPos, focusTrap. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, style, title, ariaId, footer, closable, closeIcon, onClose, children, bodyStyle, bodyProps, modalRender, onMouseDown, onMouseUp, holderRef, visible, forceRender, width, height, classNames, styles, isFixedPos, focusTrap. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'ariaId', 'onClose', 'children', 'bodyStyle', 'bodyProps', 'onMouseDown', 'onMouseUp', 'holderRef', 'forceRender', 'width', 'height', 'classNames', 'styles', 'isFixedPos', 'focusTrap', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Dialog/Content/Panel.js:1` | `no-func-assign` | error | '_extends' is a function. |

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
div              onFocus  ·  role="dialog"  ·  aria-labelledby="(dynamic)"  ·  aria-modal="true"
└─ MemoChildren  text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [MemoChildren](rc-component-dialog-memochildren.md) | `./MemoChildren` | 57.5 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PurePanel](../ant-design-ant-design/antd-components-modal-purepanel-purepanel.md) | 72.6 |

## How it compares

```mermaid
quadrantChart
    title Panel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Panel: [0.93, 0.50] radius: 8, color: #1a7f37
    VirtualListWithRef: [0.82, 0.38]
    Tooltip: [0.76, 0.90]
    Content: [0.57, 0.41]
    FixedHolder: [0.43, 0.56]
    TabNavList: [0.31, 0.59]
    SliderThumb: [0.30, 0.62]
    Form: [0.27, 0.81]
    Prompts: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.41 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.41 | 1 | [Content](rc-component-dialog-content.md) |
| 0.41 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.42 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.42 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.42 | 1 | [Form](../mui-base-ui/base-ui-react-form.md) |
| 0.42 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.42 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.43 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.43 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.43 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.43 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.43 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.43 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.43 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.44 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.44 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.44 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.44 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.44 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.44 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.44 | 1 | [ProgressIndicator](../leboncoin-spark-web/spark-ui-components-progressindicator.md) |
| 0.44 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.44 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.44 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.44 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.45 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.45 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.45 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.45 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.45 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.45 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.45 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.45 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.45 | 1 | [RadioGroup](../mui-base-ui/base-ui-react-radiogroup.md) |
| 0.45 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Dialog/Content/Panel.js`
- Read on 2026-12-02
- Fingerprint `7847545db6c2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
