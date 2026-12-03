---
component: react-component/virtual-list#es/List.js:List
name: List
repository: react-component/virtual-list
origin: installed
owner: smith3816@gmail.com
ownerSource: manifest
version: 1.6.1
score: 63.65
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.7092
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: 0.5
  performance: 0.5952
  resilience: 0.8333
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
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - theKashey/react-remove-scroll#dist/es2019/UI.js:RemoveScroll
  - react-component/collapse#es/Panel.js:CollapsePanel
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - ant-design/x#es/think/Think.js:Think
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 87b674518463
---

# List

[← all components](../../README.md) · 63.6 · react · react-component/virtual-list

**Author:** <smith3816@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title List
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["List"]{1.000, 0.500, 0.438, 0.000, 0.595, 0.709, 1.000, 0.500, 0.833, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 71% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 83% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, height, itemHeight, fullHeight, style, data, children, itemKey, virtual, direction, scrollWidth, component, onScroll, onVirtualScroll, onVisibleChange, innerProps, extraRender, styles, showScrollBar. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 62 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, height, itemHeight, fullHeight, style, data, children, itemKey, virtual, direction, scrollWidth, component, onScroll, onVirtualScroll, onVisibleChange, innerProps, extraRender, styles, showScrollBar. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 9 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

9 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/List.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/List.js:64` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: heights.id |
| `es/List.js:148` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'heights', 'itemHeight', and 'getKey' |
| `es/List.js:182` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: heightUpdatedMark |
| `es/List.js:196` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'mergedData', 'heights', 'start', 'itemHeight', and 'getKey' |
| `es/List.js:294` | `no-extra-boolean-cast` | error | Redundant double negation |
| `es/List.js:364` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'onRawWheel', and 'onFireFoxScroll' |
| `es/List.js:383` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'keepInHorizontalRange', 'offsetLeft', and 'triggerScroll' |
| `es/List.js:422` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'onVisibleChange' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                text from computed
├─ ResizeObserver
│  └─ Component
│     └─ Filler    text from prop
├─ ScrollBar       when inVirtual is true and scrollHeight is greater than height
└─ ScrollBar       when inVirtual is true and scrollWidth is greater than size.width
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Filler](rc-component-virtual-list-filler.md) | `./Filler` | 60.7 |
| ResizeObserver | `@rc-component/resize-observer` | _not audited_ |
| [ScrollBar](rc-component-virtual-list-scrollbar.md) | `./ScrollBar` | 56.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) | 65.2 |

## How it compares

```mermaid
quadrantChart
    title List
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    List: [0.93, 0.50] radius: 8, color: #1a7f37
    FixedHolder: [0.82, 0.30]
    RemoveScroll: [0.26, 0.90]
    CollapsePanel: [0.19, 0.44]
    Tooltip: [0.17, 0.78]
    Think: [0.15, 0.19]
    RawListWithRef: [0.15, 0.38]
    ForwardBubbleList: [0.10, 0.35]
    Sources: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.32 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.33 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.33 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.33 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.33 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.34 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.34 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.34 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.35 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.35 | 1 | [Marquee](../justin-chu-react-fast-marquee/react-fast-marquee-marquee.md) |
| 0.35 | 1 | [ScrollBar](rc-component-virtual-list-scrollbar.md) |
| 0.35 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.36 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.36 | 1 | [Filler](rc-component-virtual-list-filler.md) |
| 0.36 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.37 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.37 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.37 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.37 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.37 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.37 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.38 | 1 | [UploadList](../ant-design-ant-design/antd-uploadlist.md) |
| 0.39 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.39 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.39 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.39 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.40 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.40 | 1 | [NodeResizeControl](../xyflow-xyflow/xyflow-react-noderesizecontrol.md) |
| 0.40 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.40 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.40 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.40 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.40 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.40 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.40 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.41 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.41 | 1 | [Bubble](../ant-design-x/ant-design-x-bubble.md) |
| 0.41 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/List.js`
- Read on 2026-12-02
- Fingerprint `87b674518463`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
