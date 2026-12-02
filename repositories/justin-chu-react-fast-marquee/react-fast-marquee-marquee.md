---
component: justin-chu/react-fast-marquee#dist/components/Marquee.js:Marquee
name: Marquee
repository: justin-chu/react-fast-marquee
origin: installed
owner: justinchu252@gmail.com
ownerSource: manifest
version: 1.6.5
score: 66.06
dimensions:
  accessibility: null
  api-design: 0.55
  code-quality: 0.75
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: 0.75
  performance: 0.6667
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
similar:
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/x#es/mermaid/Mermaid.js:Mermaid
  - react-component/collapse#es/Collapse.js:Collapse
  - nanxiaobei/antd-img-crop#dist/antd-img-crop.esm.js:ImgCrop
  - react-component/collapse#es/Panel.js:CollapsePanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7f43d4b9018f
---

# Marquee

[← all components](../../README.md) · 66.1 · react · justin-chu/react-fast-marquee

**Author:** <justinchu252@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Marquee
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Marquee"]{1.000, 0.550, 0.500, 0.000, 0.667, 0.750, 1.000, 0.750, 0.667, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 55%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 67% |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 75% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 75% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 67% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: style, className, autoFill, play, pauseOnHover, pauseOnClick, direction, speed, delay, loop, gradient, gradientColor, gradientWidth, onFinish, onCycleComplete, onMount, children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'onFinish', 'onCycleComplete', 'onMount', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 38 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: style, className, autoFill, play, pauseOnHover, pauseOnClick, direction, speed, delay, loop, gradient, gradientColor, gradientWidth, onFinish, onCycleComplete, onMount, children. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the code its authors wrote.** The only code available is what a build produced, not the code its authors wrote, which is usual for an installed package. The checks on how code is written are left out, because nobody chose the code a build generates and nobody can fix it there. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div        text from computed
├─ div     when gradient is true
├─ div     text from i18n
│  └─ div  text from i18n
└─ div     text from i18n
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Marquee
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Marquee: [0.93, 0.50] radius: 8, color: #1a7f37
    FixedHolder: [0.82, 0.23]
    Mermaid: [0.53, 0.19]
    Collapse: [0.45, 0.22]
    ImgCrop: [0.30, 0.10]
    CollapsePanel: [0.19, 0.41]
    List: [0.16, 0.40]
    Think: [0.10, 0.21]
    RawListWithRef: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.34 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.34 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.35 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.35 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.35 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.35 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.35 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.35 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.36 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.36 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.36 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.36 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.37 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.37 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.37 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.37 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.37 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.38 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.38 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.38 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.38 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.38 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.39 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.39 | 1 | [Bubble](../ant-design-x/ant-design-x-bubble.md) |
| 0.39 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.39 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.39 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.39 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.39 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.39 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.39 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.40 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.40 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.40 | 1 | [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) |
| 0.40 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.40 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.40 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.40 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.40 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |

## Where these numbers came from

- Source: `dist/components/Marquee.js`
- Read on 2026-12-02
- Fingerprint `7f43d4b9018f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
