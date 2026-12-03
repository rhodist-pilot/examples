---
component: react-component/menu#es/Menu.js:Menu
name: Menu
repository: react-component/menu
origin: installed
owner: yiminghe@gmail.com, hualei5280@gmail.com
ownerSource: manifest
version: 1.6.3
score: 71.28
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 0.7339
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 0.5238
  resilience: 0.7297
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
  - react-component/tabs#es/Tabs.js:Tabs
  - react-component/tooltip#es/Tooltip.js:Tooltip
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - mui/base-ui#menu/positioner/MenuPositioner.mjs:MenuPositioner
  - ant-design/x#es/think/Think.js:Think
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b4c1eae7a3fa
---

# Menu

[← all components](../../README.md) · 71.3 · react · react-component/menu

**Authors:** <yiminghe@gmail.com>, <hualei5280@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Menu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Menu"]{1.000, 1.000, 0.500, 0.500, 0.000, 0.524, 0.734, 1.000, 1.000, 0.730, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 52%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 73% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 73% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 47 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, rootClassName, style, className, styles, classNames, tabIndex, items, children, direction, id, mode, inlineCollapsed, disabled, disabledOverflow, subMenuOpenDelay, subMenuCloseDelay, forceSubMenuRender, defaultOpenKeys, openKeys, activeKey, defaultActiveFirst, selectable, multiple, defaultSelectedKeys, selectedKeys, onSelect, onDeselect, inlineIndent, motion, defaultMotions, triggerSubMenuAction, builtinPlacements, itemIcon, expandIcon, overflowedIndicator, overflowedIndicatorPopupClassName, getPopupContainer, onClick, onOpenChange, onKeyDown, openAnimation, openTransitionName, _internalRenderMenuItem, _internalRenderSubMenuItem, _internalComponents, popupRender. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 46 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, rootClassName, style, className, styles, classNames, tabIndex, items, children, direction, id, mode, inlineCollapsed, disabled, disabledOverflow, subMenuOpenDelay, subMenuCloseDelay, forceSubMenuRender, defaultOpenKeys, openKeys, activeKey, defaultActiveFirst, selectable, multiple, defaultSelectedKeys, selectedKeys, onSelect, onDeselect, inlineIndent, motion, defaultMotions, triggerSubMenuAction, builtinPlacements, itemIcon, expandIcon, overflowedIndicator, overflowedIndicatorPopupClassName, getPopupContainer, onClick, onOpenChange, onKeyDown, openAnimation, openTransitionName, _internalRenderMenuItem, _internalRenderSubMenuItem, _internalComponents, popupRender. |
| Missing required inputs | Resilience & Error Handling | 19% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'rootClassName', 'style', 'className', 'styles', 'classNames', 'items', 'children', 'direction', 'inlineCollapsed', 'disabled', 'disabledOverflow', 'forceSubMenuRender', 'defaultOpenKeys', 'openKeys', 'defaultActiveFirst', 'selectedKeys', 'motion', 'defaultMotions', 'builtinPlacements', 'itemIcon', 'expandIcon', 'overflowedIndicatorPopupClassName', 'getPopupContainer', 'onKeyDown', 'openAnimation', 'openTransitionName', '_internalRenderMenuItem', '_internalRenderSubMenuItem', '_internalComponents', 'popupRender', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 25% | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 35% | The component delivers 185.0 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

5 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Menu.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/Menu.js:99` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'prefixCls' |
| `es/Menu.js:151` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'setMergedOpenKeys', 'triggerOpenKeys', 'inlineCacheOpenKeys', and 'isInlineMode' |
| `es/Menu.js:164` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'isInlineMode' |
| `es/Menu.js:193` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'refreshOverflowKeys', and 'childList' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
PrivateContext.Provider
└─ IdContext.Provider
   └─ MenuContextProvider
      ├─ PathUserContext.Provider         text from prop
      └─ div                              aria-hidden="true"
         └─ PathRegisterContext.Provider  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| IdContext.Provider | `./context/IdContext` | _not audited_ |
| MenuContextProvider | `./context/MenuContext` | _not audited_ |
| PathRegisterContext.Provider | `./context/PathContext` | _not audited_ |
| PathUserContext.Provider | `./context/PathContext` | _not audited_ |
| PrivateContext.Provider | `./context/PrivateContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.34]
    Tooltip: [0.73, 0.44]
    FixedHolder: [0.38, 0.17]
    MenuPositioner: [0.23, 0.22]
    Think: [0.14, 0.10]
    CollapsePanel: [0.12, 0.25]
    Dropdown: [0.12, 0.42]
    Sources: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.40 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.40 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.42 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.42 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.43 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.43 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.43 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.43 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.43 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.43 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.43 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.43 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.43 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.43 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.43 | 1 | [RefDrawerPopup](../react-component-drawer/rc-component-drawer-refdrawerpopup.md) |
| 0.44 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.44 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.44 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.44 | 1 | [ImgCrop](../nanxiaobei-antd-img-crop/antd-img-crop-imgcrop.md) |
| 0.44 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.44 | 1 | [ComboboxProvider](../leboncoin-spark-web/spark-ui-components-comboboxprovider.md) |
| 0.44 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.44 | 1 | [Marquee](../justin-chu-react-fast-marquee/react-fast-marquee-marquee.md) |
| 0.44 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.44 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.44 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.45 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.45 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.45 | 1 | [ColorPicker](../ant-design-ant-design/antd-colorpicker.md) |
| 0.45 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.45 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.45 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.45 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.46 | 1 | [DropdownProvider](../leboncoin-spark-web/spark-ui-components-dropdownprovider.md) |
| 0.46 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.46 | 1 | [AccordionItem](../mui-base-ui/base-ui-react-accordionitem.md) |
| 0.46 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.46 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Menu.js`
- Read on 2026-12-02
- Fingerprint `b4c1eae7a3fa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
