---
component: react-component/table#es/FixedHolder/index.js:FixedHolder
name: FixedHolder
repository: react-component/table
origin: installed
owner: yiminghe@gmail.com, afc163@gmail.com
ownerSource: manifest
version: 1.12.1
score: 59.7
dimensions:
  accessibility: null
  api-design: 0.5167
  code-quality: 0.95
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.5238
  resilience: 0.6852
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
  - test-existence
  - translatable-text
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/listy#es/RawList/index.js:RawListWithRef
  - theKashey/react-remove-scroll#dist/es2019/UI.js:RemoveScroll
  - react-component/progress#es/Circle/PtgCircle.js:PtgCircle
  - react-component/collapse#es/Panel.js:CollapsePanel
  - react-component/collapse#es/PanelContent.js:PanelContent
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1f37f27a7059
---

# FixedHolder

[← all components](../../README.md) · 59.7 · react · react-component/table

**Authors:** <yiminghe@gmail.com>, <afc163@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title FixedHolder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FixedHolder"]{1.000, 0.517, 0.214, 0.000, 0.524, 0.950, 1.000, 0.000, 0.685, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 52%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 52%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 69% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, style, noData, columns, flattenColumns, colWidths, colGroup, columCount, stickyOffsets, direction, fixHeader, stickyTopOffset, stickyBottomOffset, stickyClassName, scrollX, tableLayout, onScroll, maxContentScroll, children. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className, style, noData, columns, flattenColumns, colWidths, colGroup, columCount, stickyOffsets, direction, fixHeader, stickyTopOffset, stickyBottomOffset, stickyClassName, scrollX, tableLayout, onScroll, maxContentScroll, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 6% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'style', 'columns', 'flattenColumns', 'colWidths', 'colGroup', 'columCount', 'stickyOffsets', 'direction', 'fixHeader', 'stickyTopOffset', 'stickyBottomOffset', 'stickyClassName', 'scrollX', 'onScroll', 'maxContentScroll', 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 7 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

7 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/FixedHolder/index.js:13` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'colWidths' |
| `es/FixedHolder/index.js:21` | `react/exhaustive-deps` | error | React Hook useMemo has a complex expression in the dependency array. |
| `es/FixedHolder/index.js:45` | `no-unused-vars` | error | Variable 'maxContentScroll' is declared but never used. Unused variables should start with a '_'. |
| `es/FixedHolder/index.js:61` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'ref' |
| `es/FixedHolder/index.js:85` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'onScroll', and 'direction' |
| `es/FixedHolder/index.js:110` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'ScrollBarColumn' |
| `es/FixedHolder/index.js:111` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'ScrollBarColumn' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ TableComponent  text from computed
   └─ ColGroup     when isColGroupEmpty is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ColGroup | `../ColGroup` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title FixedHolder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FixedHolder: [0.93, 0.50] radius: 8, color: #1a7f37
    RawListWithRef: [0.82, 0.55]
    RemoveScroll: [0.57, 0.84]
    PtgCircle: [0.44, 0.56]
    CollapsePanel: [0.29, 0.58]
    PanelContent: [0.25, 0.45]
    Think: [0.15, 0.44]
    ForwardBubbleList: [0.08, 0.53]
    Flex: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.21 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.22 | 1 | [PtgCircle](../react-component-progress/rc-component-progress-ptgcircle.md) |
| 0.23 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.23 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.24 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.24 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |
| 0.24 | 1 | [Flex](../ant-design-ant-design/antd-flex.md) |
| 0.25 | 1 | [InternalPanel](../ant-design-ant-design/antd-internalpanel.md) |
| 0.25 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.26 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.26 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.26 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.26 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.26 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.26 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.26 | 1 | [GroupHeaderWithRef](../react-component-listy/rc-component-listy-groupheaderwithref.md) |
| 0.26 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.26 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.27 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.27 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.27 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.27 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.27 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.27 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.28 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.28 | 1 | [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) |
| 0.29 | 1 | [ScrollBar](../react-component-virtual-list/rc-component-virtual-list-scrollbar.md) |
| 0.29 | 1 | [StepIcon](../react-component-steps/rc-component-steps-stepicon.md) |
| 0.29 | 1 | [Mermaid](../ant-design-x/ant-design-x-mermaid.md) |
| 0.29 | 1 | [Notifications](../react-component-notification/rc-component-notification-notifications.md) |
| 0.29 | 1 | [Switch](../leboncoin-spark-web/spark-ui-components-switch.md) |
| 0.29 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.29 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.29 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.29 | 1 | [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) |
| 0.29 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.30 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/FixedHolder/index.js`
- Read on 2026-12-02
- Fingerprint `1f37f27a7059`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
