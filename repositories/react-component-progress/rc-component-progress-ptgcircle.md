---
component: react-component/progress#es/Circle/PtgCircle.js:PtgCircle
name: PtgCircle
repository: react-component/progress
origin: installed
owner: null
ownerSource: null
version: 1.1.0
score: 61.82
dimensions:
  accessibility: null
  api-design: 0.475
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.6667
  resilience: 0.0909
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - required-input-defaults
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/listy#es/GroupHeader.js:GroupHeaderWithRef
  - mui/base-ui#combobox/input/ComboboxInput.mjs:ComboboxInput
  - react-component/collapse#es/PanelContent.js:PanelContent
  - react-component/notification#es/NotificationList/Content.js:Content
  - ant-design/x#es/attachments/PlaceholderUploader.js:Placeholder
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ef27922b8f72
---

# PtgCircle

[← all components](../../README.md) · 61.8 · react · react-component/progress

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PtgCircle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PtgCircle"]{1.000, 0.475, 0.214, 0.000, 0.667, 1.000, 1.000, 1.000, 0.091, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 48%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 9%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, color, gradientId, radius, className, style, ptg, strokeLinecap, strokeWidth, size, gapDegree. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, color, gradientId, radius, className, style, ptg, strokeLinecap, strokeWidth, size, gapDegree. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 9% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'color', 'gradientId', 'radius', 'className', 'style', 'ptg', 'strokeLinecap', 'strokeWidth', 'size', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ mask           text from prop
└─ foreignObject
   └─ Block
      └─ Block
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **mask** — Rhodist could not tell what kind of element \<mask> is.
- (~) **foreignObject** — Rhodist could not tell what kind of element \<foreignObject> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Block](../leboncoin-spark-web/spark-ui-icons-block.md) | — | 61.9 |

## How it compares

```mermaid
quadrantChart
    title PtgCircle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PtgCircle: [0.93, 0.50] radius: 8, color: #1a7f37
    GroupHeaderWithRef: [0.82, 0.44]
    ComboboxInput: [0.63, 0.54]
    PanelContent: [0.38, 0.36]
    Content: [0.25, 0.62]
    Placeholder: [0.18, 0.72]
    RawListWithRef: [0.17, 0.48]
    InternalPanel: [0.16, 0.90]
    SelectPopup: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.16 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.18 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.19 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.20 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.20 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.20 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.21 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.21 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.21 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.22 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.22 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.22 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.22 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.23 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.23 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.23 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.23 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.23 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.24 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.24 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.24 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.24 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.24 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.24 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.24 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.24 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.25 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.25 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.25 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.25 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.25 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.25 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.25 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.25 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.25 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.25 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.25 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.25 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.25 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |

## Where these numbers came from

- Source: `es/Circle/PtgCircle.js`
- Read on 2026-12-02
- Fingerprint `ef27922b8f72`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
