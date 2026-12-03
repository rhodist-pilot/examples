---
component: react-component/tabs#es/Tabs.js:Tabs
name: Tabs
repository: react-component/tabs
origin: installed
owner: yiminghe@gmail.com
ownerSource: manifest
version: 2.0.0
score: 65.9
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 0.4524
  resilience: 0.7536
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
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/tabs#es/TabNavList/index.js:TabNavList
  - ant-design/x#es/attachments/index.js:Attachments
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/x#es/prompts/index.js:Prompts
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 50833fa170ee
---

# Tabs

[← all components](../../README.md) · 65.9 · react · react-component/tabs

**Author:** <yiminghe@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Tabs
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Tabs"]{1.000, 0.500, 0.438, 0.000, 0.452, 1.000, 1.000, 0.754, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 0 of 2 | 45%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, prefixCls, className, items, direction, activeKey, defaultActiveKey, editable, animated, tabPosition, tabBarGutter, tabBarStyle, tabBarExtraContent, locale, more, destroyOnHidden, renderTabBar, onChange, onTabClick, onTabScroll, getPopupContainer, popupClassName, indicator, classNames, styles. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, prefixCls, className, items, direction, activeKey, defaultActiveKey, editable, animated, tabPosition, tabBarGutter, tabBarStyle, tabBarExtraContent, locale, more, destroyOnHidden, renderTabBar, onChange, onTabClick, onTabScroll, getPopupContainer, popupClassName, indicator, classNames, styles. |
| Missing required inputs | Resilience & Error Handling | 26% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', 'direction', 'activeKey', 'editable', 'animated', 'tabBarGutter', 'tabBarStyle', 'tabBarExtraContent', 'locale', 'more', 'destroyOnHidden', 'renderTabBar', 'onTabScroll', 'getPopupContainer', 'popupClassName', 'indicator', 'classNames', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 28% | The component delivers 257.1 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/menu, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Lint violations | Code Quality | 40% | Fix the 4 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

4 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Tabs.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/Tabs.js:72` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'setMergedActiveKey', 'tabs.length', and 'tabs' |
| `es/Tabs.js:75` | `react/exhaustive-deps` | error | React Hook useEffect has a complex expression in the dependency array. |
| `es/Tabs.js:83` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'setMergedId', and 'id' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TabContext.Provider
└─ div
   ├─ TabNavListWrapper
   └─ TabPanelList
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| TabContext.Provider | `./TabContext` | _not audited_ |
| TabNavListWrapper | `./TabNavList/Wrapper` | _not audited_ |
| TabPanelList | `./TabPanelList` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    TabNavList: [0.82, 0.30]
    Attachments: [0.50, 0.39]
    Tooltip: [0.48, 0.61]
    FixedHolder: [0.42, 0.28]
    Prompts: [0.23, 0.21]
    Collapse: [0.18, 0.24]
    VirtualListWithRef: [0.12, 0.10]
    MotionTreeNode: [0.08, 0.27]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [TabNavList](rc-component-tabs-tabnavlist.md) |
| 0.30 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.30 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.31 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.32 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.33 | 1 | [Collapse](../react-component-collapse/rc-component-collapse-collapse.md) |
| 0.33 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.33 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.34 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.34 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.34 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.34 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.34 | 1 | [Cascader](../react-component-cascader/rc-component-cascader-cascader.md) |
| 0.35 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.35 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.35 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.35 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.35 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.35 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.36 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.36 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.36 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.36 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.36 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.36 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.36 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.36 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.36 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.36 | 1 | [RefSelectTrigger](../react-component-select/rc-component-select-refselecttrigger.md) |
| 0.36 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.36 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.36 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.36 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.36 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.36 | 1 | [Form](../mui-base-ui/base-ui-react-form.md) |
| 0.37 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.37 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.37 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Tabs.js`
- Read on 2026-12-02
- Fingerprint `50833fa170ee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
