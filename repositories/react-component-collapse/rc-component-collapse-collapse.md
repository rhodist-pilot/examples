---
component: react-component/collapse#es/Collapse.js:Collapse
name: Collapse
repository: react-component/collapse
origin: installed
owner: null
ownerSource: null
version: 1.3.0
score: 58.53
dimensions:
  accessibility: 0
  api-design: 0.5833
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: 1
  performance: 0.5952
  resilience: 0.7179
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/collapse#es/PanelContent.js:PanelContent
  - ant-design/ant-design#components/splitter/Panel.tsx:InternalPanel
  - react-component/listy#es/GroupHeader.js:GroupHeaderWithRef
  - react-component/listy#es/RawList/index.js:RawListWithRef
  - ant-design/x#es/thought-chain/index.js:ThoughtChain
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c4913ca817a4
---

# Collapse

[← all components](../../README.md) · 58.5 · react · react-component/collapse

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Collapse
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Collapse"]{0.000, 1.000, 0.583, 0.438, 0.000, 0.595, 1.000, 1.000, 1.000, 0.718, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 72% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, destroyOnHidden, style, accordion, className, children, collapsible, openMotion, expandIcon, activeKey, defaultActiveKey, onChange, items, classNames, styles. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, destroyOnHidden, style, accordion, className, children, collapsible, openMotion, expandIcon, activeKey, defaultActiveKey, onChange, items, classNames, styles. |
| Missing required inputs | Resilience & Error Handling | 15% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'style', 'className', 'children', 'collapsible', 'openMotion', 'expandIcon', 'activeKey', 'defaultActiveKey', 'items', 'classNames', 'styles', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 57% | The component delivers 74.8 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Collapse.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  text from prop  ·  role="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Collapse
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Collapse: [0.93, 0.50] radius: 8, color: #1a7f37
    PanelContent: [0.82, 0.49]
    InternalPanel: [0.79, 0.88]
    GroupHeaderWithRef: [0.44, 0.55]
    RawListWithRef: [0.42, 0.58]
    ThoughtChain: [0.41, 0.50]
    FixedHolder: [0.27, 0.53]
    Flex: [0.26, 0.90]
    Mermaid: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [PanelContent](rc-component-collapse-panelcontent.md) |
| 0.23 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.25 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.25 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.25 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.26 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.26 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.27 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.27 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.27 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.28 | 1 | [Content · @rc-component/notification](../react-component-notification/rc-component-notification-content.md) |
| 0.29 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.29 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.29 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.30 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.30 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.30 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.31 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.31 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.31 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.31 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.31 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.31 | 1 | [CollapsePanel](rc-component-collapse-collapsepanel.md) |
| 0.31 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.31 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.31 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.32 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.32 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.32 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.32 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.32 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.32 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.32 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.32 | 1 | [Placeholder](../ant-design-x/ant-design-x-placeholder.md) |
| 0.32 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.32 | 1 | [Content · @rc-component/dialog](../react-component-dialog/rc-component-dialog-content.md) |
| 0.32 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Collapse.js`
- Read on 2026-12-02
- Fingerprint `c4913ca817a4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
