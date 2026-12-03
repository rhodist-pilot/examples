---
component: react-component/drawer#es/DrawerPopup.js:RefDrawerPopup
name: RefDrawerPopup
repository: react-component/drawer
origin: installed
owner: 155259966@qq.com
ownerSource: manifest
version: 1.4.4
score: 57.61
dimensions:
  accessibility: null
  api-design: 0.3333
  code-quality: 0.75
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 1
  performance: 0.5952
  resilience: 0.1579
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - input-documentation
  - required-input-defaults
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/tabs#es/Tabs.js:Tabs
  - mui/base-ui#toggle/Toggle.mjs:Toggle
  - react-component/trigger#es/Popup/index.js:Popup
  - react-component/listy#es/VirtualList/index.js:VirtualListWithRef
  - mui/base-ui#meter/root/MeterRoot.mjs:MeterRoot
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7714c6e1aece
---

# RefDrawerPopup

[← all components](../../README.md) · 57.6 · react · react-component/drawer

**Author:** <155259966@qq.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title RefDrawerPopup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RefDrawerPopup"]{1.000, 0.333, 0.214, 0.000, 0.595, 0.750, 1.000, 1.000, 0.158, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 33%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 75% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 16%, below threshold |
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
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 38 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, open, placement, inline, push, forceRender, autoFocus, focusTrap, classNames, rootClassName, rootStyle, zIndex, className, id, style, motion, width, height, size, maxSize, children, mask, maskClosable, maskMotion, maskClassName, maskStyle, afterOpenChange, onClose, onMouseEnter, onMouseOver, onMouseLeave, onClick, onKeyDown, onKeyUp, styles, drawerRender, resizable, defaultSize. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, open, placement, inline, push, forceRender, autoFocus, focusTrap, classNames, rootClassName, rootStyle, zIndex, className, id, style, motion, width, height, size, maxSize, children, mask, maskClosable, maskMotion, maskClassName, maskStyle, afterOpenChange, onClose, onMouseEnter, onMouseOver, onMouseLeave, onClick, onKeyDown, onKeyUp, styles, drawerRender, resizable, defaultSize. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 16% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'placement', 'inline', 'forceRender', 'autoFocus', 'focusTrap', 'classNames', 'rootClassName', 'rootStyle', 'className', 'id', 'style', 'motion', 'width', 'height', 'maxSize', 'children', 'mask', 'maskClosable', 'maskMotion', 'maskClassName', 'maskStyle', 'afterOpenChange', 'onClose', 'onMouseEnter', 'onMouseOver', 'onMouseLeave', 'onClick', 'onKeyDown', 'onKeyUp', 'resizable', 'defaultSize', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 60% | The component delivers 67.4 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/motion, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/DrawerPopup.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/DrawerPopup.js:94` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'parentContext' |
| `es/DrawerPopup.js:102` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'parentContext' |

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
DrawerContext.Provider
└─ div                  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DrawerContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title RefDrawerPopup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RefDrawerPopup: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.76]
    Toggle: [0.35, 0.67]
    Popup: [0.30, 0.52]
    VirtualListWithRef: [0.26, 0.41]
    MeterRoot +1 tied: [0.23, 0.90]
    Tooltip: [0.22, 0.85]
    FixedHolder: [0.12, 0.56]
    Content: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.41 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.41 | 1 | [Popup](../react-component-trigger/rc-component-trigger-popup.md) |
| 0.41 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.41 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.41 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.41 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.41 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.41 | 1 | [BaseInput](../react-component-input/rc-component-input-baseinput.md) |
| 0.42 | 1 | [Notification](../react-component-notification/rc-component-notification-notification.md) |
| 0.42 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.42 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.42 | 1 | [Input](../react-component-select/rc-component-select-input.md) |
| 0.43 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.43 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.43 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |
| 0.43 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.43 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.43 | 1 | [Menu](../react-component-menu/rc-component-menu-menu.md) |
| 0.44 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.44 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.44 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.44 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.44 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.44 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.44 | 1 | [Placeholder](../react-component-tour/rc-component-tour-placeholder.md) |
| 0.44 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.44 | 1 | [AccordionRoot](../mui-base-ui/base-ui-react-accordionroot.md) |
| 0.44 | 1 | [RawListWithRef](../react-component-listy/rc-component-listy-rawlistwithref.md) |
| 0.44 | 1 | [SliderThumb](../mui-base-ui/base-ui-react-sliderthumb.md) |
| 0.44 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.44 | 1 | [SelectProvider](../leboncoin-spark-web/spark-ui-components-selectprovider.md) |
| 0.44 | 1 | [Group](../ant-design-ant-design/antd-components-radio-group-group.md) |
| 0.44 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.44 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.44 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.44 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/DrawerPopup.js`
- Read on 2026-12-02
- Fingerprint `7714c6e1aece`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
