---
component: react-component/notification#es/Notifications.js:Notifications
name: Notifications
repository: react-component/notification
origin: installed
owner: yiminghe@gmail.com, skyking_H@hotmail.com, hust2012jiangkai@gmail.com
ownerSource: manifest
version: 2.1.1
score: 60.44
dimensions:
  accessibility: null
  api-design: 0.6167
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.6667
  resilience: 0.4833
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-documentation
  - pluralization
  - required-input-defaults
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - ant-design/x#es/bubble/BubbleList.js:ForwardBubbleList
  - mui/base-ui#utils/FloatingPortalLite.mjs:FloatingPortalLite
  - ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - react-component/collapse#es/PanelContent.js:PanelContent
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ad91eedbb698
---

# Notifications

[← all components](../../README.md) · 60.4 · react · react-component/notification

**Authors:** <yiminghe@gmail.com>, <skyking_H@hotmail.com>, <hust2012jiangkai@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Notifications
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Notifications"]{1.000, 0.617, 0.214, 0.000, 0.667, 0.938, 1.000, 0.000, 0.483, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 62%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 48%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, container, motion, maxCount, pauseOnHover, classNames, styles, components, className, style, onAllRemoved, stack, renderNotifications. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, container, motion, maxCount, pauseOnHover, classNames, styles, components, className, style, onAllRemoved, stack, renderNotifications. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Missing required inputs | Resilience & Error Handling | 42% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'motion', 'maxCount', 'pauseOnHover', 'classNames', 'styles', 'components', 'stack', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 60% | The component delivers 67.2 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Notifications.js:69` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'placements' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ NotificationList  for each item
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NotificationList | `./NotificationList` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Notifications
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Notifications: [0.93, 0.50] radius: 8, color: #1a7f37
    ForwardBubbleList: [0.82, 0.51]
    FloatingPortalLite: [0.52, 0.56]
    InternalPanel: [0.48, 0.90]
    FixedHolder: [0.48, 0.48]
    PanelContent: [0.45, 0.42]
    PtgCircle: [0.42, 0.54]
    GroupHeaderWithRef: [0.14, 0.50]
    RawListWithRef: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.29 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.29 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.29 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.29 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.29 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.31 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.31 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.31 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.31 | 1 | [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) |
| 0.31 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.32 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.32 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.32 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.32 | 1 | [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) |
| 0.32 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.32 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.33 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.33 | 1 | [FloatingPortal](../mui-base-ui/base-ui-react-floatingportal.md) |
| 0.33 | 1 | [Content · @rc-component/notification](rc-component-notification-content.md) |
| 0.33 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.33 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.33 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.34 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.34 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.34 | 1 | [Handles](../react-component-slider/rc-component-slider-handles.md) |
| 0.34 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.34 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.35 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.35 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.35 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.35 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.35 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.35 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.35 | 1 | [Panel](../xyflow-xyflow/xyflow-react-panel.md) |
| 0.35 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.35 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Notifications.js`
- Read on 2026-12-02
- Fingerprint `ad91eedbb698`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
