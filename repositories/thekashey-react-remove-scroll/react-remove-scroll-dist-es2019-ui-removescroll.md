---
component: theKashey/react-remove-scroll#dist/es2019/UI.js:RemoveScroll
name: RemoveScroll
repository: theKashey/react-remove-scroll
origin: installed
owner: thekashey@gmail.com
ownerSource: manifest
version: 2.7.2
score: 71.44
dimensions:
  accessibility: null
  api-design: 0.6167
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.475
  i18n: 1
  performance: 0.8572
  resilience: 0.6944
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - required-input-defaults
  - test-existence
  - typed-inputs
similar:
  - ant-design/ant-design#components/flex/index.tsx:Flex
  - react-component/collapse#es/PanelContent.js:PanelContent
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - react-component/progress#es/Circle/PtgCircle.js:PtgCircle
  - vercel/next.js#dist/esm/pages/_document.js:NextScript
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 846843384c91
---

# RemoveScroll

[← all components](../../README.md) · 71.4 · react · theKashey/react-remove-scroll

**Author:** <thekashey@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title RemoveScroll
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RemoveScroll"]{1.000, 0.617, 0.475, 0.000, 0.857, 0.917, 1.000, 1.000, 0.694, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 62%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 48%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 69% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: forwardProps, children, className, removeScrollBar, enabled, shards, sideCar, noRelative, noIsolation, inert, allowPinchZoom, as, gapMode. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: forwardProps, children, className, removeScrollBar, enabled, shards, sideCar, noRelative, noIsolation, inert, allowPinchZoom, as, gapMode. |
| Missing required inputs | Resilience & Error Handling | 8% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'className', 'removeScrollBar', 'enabled', 'shards', 'sideCar', 'noRelative', 'noIsolation', 'inert', 'allowPinchZoom', 'gapMode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ SideCar      when enabled is true
└─ Container    text from prop  ·  when forwardProps is false
   └─ children  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title RemoveScroll
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RemoveScroll: [0.93, 0.50] radius: 8, color: #1a7f37
    Flex: [0.82, 0.54]
    PanelContent: [0.35, 0.25]
    FixedHolder: [0.29, 0.28]
    PtgCircle: [0.29, 0.32]
    NextScript · next +1 tied: [0.20, 0.10]
    InternalPanel: [0.18, 0.53]
    Filler: [0.10, 0.30]
    ComboboxInput: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.20 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.21 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.21 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.23 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.23 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.24 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.25 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.25 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.25 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.26 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.26 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.26 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.26 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.26 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.26 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.27 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.27 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.27 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.27 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.27 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.27 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.27 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.27 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.27 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.27 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.27 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.28 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.28 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.28 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.28 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.28 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.28 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.28 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.29 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/es2019/UI.js`
- Read on 2026-12-02
- Fingerprint `846843384c91`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
