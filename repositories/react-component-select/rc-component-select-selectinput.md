---
component: react-component/select#es/SelectInput/index.js:SelectInput
name: SelectInput
repository: react-component/select
origin: installed
owner: null
ownerSource: null
version: 1.12.1
score: 63.26
dimensions:
  accessibility: 1
  api-design: 0.4
  code-quality: 0.75
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: 0.8
  performance: 0.5238
  resilience: 0.08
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
  - simple-functions
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - react-component/tabs#es/Tabs.js:Tabs
  - react-component/tabs#es/TabNavList/index.js:TabNavList
  - react-component/select#es/SelectTrigger.js:RefSelectTrigger
  - react-component/table#es/FixedHolder/index.js:FixedHolder
  - ant-design/x#es/attachments/index.js:Attachments
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 7ba6d3f1b995
---

# SelectInput

[← all components](../../README.md) · 63.3 · react · react-component/select

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SelectInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SelectInput"]{1.000, 1.000, 0.400, 0.214, 0.000, 0.524, 0.750, 1.000, 0.800, 0.080, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 52%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 75% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 8%, below threshold |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, prefix, suffix, clearIcon, clearLabel, clearTabIndex, children, multiple, displayValues, placeholder, mode, searchValue, onSearch, onSearchSubmit, onInputBlur, maxLength, autoFocus, onMouseDown, onClearMouseDown, onInputKeyDown, onSelectorRemove, tokenWithEnter, components. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 37 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: prefixCls, className, style, prefix, suffix, clearIcon, clearLabel, clearTabIndex, children, multiple, displayValues, placeholder, mode, searchValue, onSearch, onSearchSubmit, onInputBlur, maxLength, autoFocus, onMouseDown, onClearMouseDown, onInputKeyDown, onSelectorRemove, tokenWithEnter, components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing required inputs | Resilience & Error Handling | 8% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'prefixCls', 'className', 'style', 'prefix', 'suffix', 'clearIcon', 'clearLabel', 'clearTabIndex', 'children', 'multiple', 'displayValues', 'placeholder', 'mode', 'searchValue', 'onSearch', 'onSearchSubmit', 'onInputBlur', 'maxLength', 'autoFocus', 'onClearMouseDown', 'onSelectorRemove', 'tokenWithEnter', 'components', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 11 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Dependency weight | Performance | 58% | The component delivers 71.1 KB of code from outside its repository, most of it from @rc-component/util, @rc-component/overflow, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

11 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/SelectInput/index.js:1` | `no-func-assign` | error | '_extends' is a function. |
| `es/SelectInput/index.js:26` | `no-unused-vars` | error | Variable 'displayValues' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:27` | `no-unused-vars` | error | Variable 'placeholder' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:30` | `no-unused-vars` | error | Variable 'searchValue' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:31` | `no-unused-vars` | error | Variable 'onSearch' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:32` | `no-unused-vars` | error | Variable 'onSearchSubmit' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:33` | `no-unused-vars` | error | Variable 'onInputBlur' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:35` | `no-unused-vars` | error | Variable 'maxLength' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:36` | `no-unused-vars` | error | Variable 'autoFocus' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:41` | `no-unused-vars` | error | Variable 'onSelectorRemove' is declared but never used. Unused variables should start with a '_'. |
| `es/SelectInput/index.js:43` | `no-unused-vars` | error | Variable 'tokenWithEnter' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
SelectInputContext.Provider
└─ div                       text from computed
   ├─ Affix                  text from prop
   ├─ SelectContent
   ├─ Affix                  text from prop
   ├─ button                 text from prop  ·  when isReactRenderable(…) is true  ·  onKeyDown  ·  aria-label="(dynamic)"
   └─ children               text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Affix | `./Affix` | _not audited_ |
| [SelectContent](rc-component-select-selectcontent.md) | `./Content` | 69.0 |
| SelectInputContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SelectInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectInput: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.68]
    TabNavList: [0.78, 0.31]
    RefSelectTrigger: [0.52, 0.63]
    FixedHolder: [0.43, 0.26]
    Attachments: [0.34, 0.47]
    Sources: [0.19, 0.10]
    CollapsePanel: [0.16, 0.45]
    Think: [0.08, 0.11]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.45 | 1 | [Tabs](../react-component-tabs/rc-component-tabs-tabs.md) |
| 0.45 | 1 | [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) |
| 0.46 | 1 | [RefSelectTrigger](rc-component-select-refselecttrigger.md) |
| 0.46 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.46 | 1 | [Attachments](../ant-design-x/ant-design-x-attachments.md) |
| 0.47 | 1 | [Sources](../ant-design-x/ant-design-x-sources.md) |
| 0.47 | 1 | [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) |
| 0.47 | 1 | [Think](../ant-design-x/ant-design-x-think.md) |
| 0.47 | 1 | [Tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.48 | 1 | [ThoughtChain.Item](../ant-design-x/ant-design-x-thoughtchain-item.md) |
| 0.48 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.48 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.48 | 1 | [Panel](../react-component-dialog/rc-component-dialog-panel.md) |
| 0.48 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.48 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.48 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.49 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.49 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.49 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.49 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.49 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.49 | 1 | [MotionTreeNode](../react-component-tree/rc-component-tree-motiontreenode.md) |
| 0.49 | 1 | [List](../react-component-virtual-list/rc-component-virtual-list-list.md) |
| 0.49 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.49 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.49 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.50 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.50 | 1 | [PanelContent](../react-component-collapse/rc-component-collapse-panelcontent.md) |
| 0.50 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.50 | 1 | [QRCode](../ant-design-ant-design/antd-qrcode.md) |
| 0.50 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.50 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.50 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.50 | 1 | [ThoughtChain](../ant-design-x/ant-design-x-thoughtchain.md) |
| 0.50 | 1 | [ComboboxPopup](../mui-base-ui/base-ui-react-comboboxpopup.md) |
| 0.50 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.51 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/SelectInput/index.js`
- Read on 2026-12-02
- Fingerprint `7ba6d3f1b995`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
