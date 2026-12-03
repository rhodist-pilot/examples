---
component: ant-design/x#es/bubble/BubbleList.js:ForwardBubbleList
name: ForwardBubbleList
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 60.76
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.8917
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.4286
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - pluralization
  - required-input-defaults
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - react-component/listy#es/RawList/index.js:RawListWithRef
  - react-component/progress#es/Circle/PtgCircle.js:PtgCircle
  - mui/base-ui#combobox/input/ComboboxInput.mjs:ComboboxInput
  - react-component/table#es/VirtualTable/BodyLine.js:ResponseBodyLine
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 147b28bc3299
---

# ForwardBubbleList

[← all components](../../README.md) · 60.8 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ForwardBubbleList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ForwardBubbleList"]{1.000, 0.667, 0.143, 0.000, 0.500, 0.892, 1.000, 0.800, 0.429, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 43%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, className, styles, classNames, style, items, autoScroll, role, onScroll. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, rootClassName, className, styles, classNames, style, items, autoScroll, role, onScroll. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 14% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'items', 'role', 'onScroll', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 37% | The component delivers 173.7 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Bundle size | Performance | 54% | Raw bundle is 59258 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/bubble/BubbleList.js:33` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'bubblesRef' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   └─ div                text from i18n
      └─ BubbleListItem  for each item
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BubbleListItem | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ForwardBubbleList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ForwardBubbleList: [0.93, 0.50] radius: 8, color: #1a7f37
    FixedHolder: [0.82, 0.40]
    RawListWithRef: [0.79, 0.56]
    PtgCircle: [0.59, 0.60]
    ComboboxInput: [0.49, 0.70]
    ResponseBodyLine: [0.48, 0.44]
    Notifications: [0.25, 0.47]
    Content: [0.13, 0.90]
    ThoughtChain: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.24 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.25 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.26 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.26 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.27 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.28 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.28 | 1 | [ThoughtChain](ant-design-x-thoughtchain.md) |
| 0.28 | 1 | [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) |
| 0.28 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.29 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.29 | 1 | [Handles](../react-component-slider/rc-component-slider-handles.md) |
| 0.29 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.30 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.30 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.30 | 1 | [Placeholder](ant-design-x-placeholder.md) |
| 0.30 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.30 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.31 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.31 | 1 | [ThoughtChain.Item](ant-design-x-thoughtchain-item.md) |
| 0.31 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.31 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.31 | 1 | [Looper](../ant-design-ant-design/antd-looper.md) |
| 0.31 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.31 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.31 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.31 | 1 | [ForwardSystemBubble](ant-design-x-forwardsystembubble.md) |
| 0.31 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.31 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.31 | 1 | [StickyScrollBar](../react-component-table/rc-component-table-stickyscrollbar.md) |
| 0.31 | 1 | [Think](ant-design-x-think.md) |
| 0.31 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.31 | 1 | [ForwardDividerBubble](ant-design-x-forwarddividerbubble.md) |
| 0.31 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.31 | 1 | [Welcome](ant-design-x-welcome.md) |
| 0.32 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.32 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.32 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.32 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.32 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |

## Where these numbers came from

- Source: `es/bubble/BubbleList.js`
- Read on 2026-12-02
- Fingerprint `147b28bc3299`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
