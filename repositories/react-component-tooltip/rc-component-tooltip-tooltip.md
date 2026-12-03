---
component: react-component/tooltip#es/Tooltip.js:Tooltip
name: Tooltip
repository: react-component/tooltip
origin: installed
owner: yiminghe@gmail.com
ownerSource: manifest
version: 1.5.3
score: 69.06
dimensions:
  accessibility: null
  api-design: 0.5167
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: 1
  performance: 0.6667
  resilience: 0.75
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
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - mui/base-ui#navigation-menu/positioner/NavigationMenuPositioner.mjs:NavigationMenuPositioner
  - mui/base-ui#tooltip/positioner/TooltipPositioner.mjs:TooltipPositioner
  - mui/base-ui#combobox/positioner/ComboboxPositioner.mjs:ComboboxPositioner
  - mui/base-ui#preview-card/positioner/PreviewCardPositioner.mjs:PreviewCardPositioner
  - mui/base-ui#popover/positioner/PopoverPositioner.mjs:PopoverPositioner
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 0ab68f9fa5f1
---

# Tooltip

[← all components](../../README.md) · 69.1 · react · react-component/tooltip

**Author:** <yiminghe@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Tooltip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Tooltip"]{1.000, 0.517, 0.438, 0.000, 0.667, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 52%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: trigger, mouseEnterDelay, mouseLeaveDelay, prefixCls, children, onVisibleChange, afterVisibleChange, motion, placement, align, destroyOnHidden, defaultVisible, getTooltipContainer, arrowContent, overlay, id, showArrow, classNames, styles. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: trigger, mouseEnterDelay, mouseLeaveDelay, prefixCls, children, onVisibleChange, afterVisibleChange, motion, placement, align, destroyOnHidden, defaultVisible, getTooltipContainer, arrowContent, overlay, id, showArrow, classNames, styles. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Missing required inputs | Resilience & Error Handling | 25% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', 'onVisibleChange', 'afterVisibleChange', 'motion', 'defaultVisible', 'getTooltipContainer', 'arrowContent', 'overlay', 'id', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 38% | The component delivers 160.0 KB of code from outside its repository, most of it from @rc-component/trigger, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `es/Tooltip.js:1` | `no-func-assign` | error | '_extends' is a function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Trigger  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Trigger | `@rc-component/trigger` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tooltip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuPositioner: [0.82, 0.40]
    TooltipPositioner: [0.70, 0.37]
    ComboboxPositioner: [0.68, 0.19]
    PreviewCardPositioner: [0.62, 0.37]
    PopoverPositioner: [0.60, 0.28]
    MenuPositioner: [0.53, 0.20]
    SelectPositioner: [0.50, 0.10]
    MeterRoot +1 tied: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |
| 0.20 | 1 | [TooltipPositioner](../mui-base-ui/base-ui-react-tooltippositioner.md) |
| 0.20 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.21 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.21 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.21 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.21 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.23 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.23 | 1 | [Prompts](../ant-design-x/ant-design-x-prompts.md) |
| 0.23 | 1 | [ForwardSystemBubble](../ant-design-x/ant-design-x-forwardsystembubble.md) |
| 0.24 | 1 | [Tour](../ant-design-ant-design/antd-tour.md) |
| 0.24 | 1 | [ForwardDividerBubble](../ant-design-x/ant-design-x-forwarddividerbubble.md) |
| 0.25 | 1 | [Cell](../react-component-table/rc-component-table-cell.md) |
| 0.25 | 1 | [VirtualListWithRef](../react-component-listy/rc-component-listy-virtuallistwithref.md) |
| 0.25 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.25 | 1 | [Menubar](../mui-base-ui/base-ui-react-menubar.md) |
| 0.25 | 1 | [Welcome](../ant-design-x/ant-design-x-welcome.md) |
| 0.25 | 1 | [Content](../react-component-dialog/rc-component-dialog-content.md) |
| 0.26 | 1 | [Toggle](../mui-base-ui/base-ui-react-toggle.md) |
| 0.26 | 1 | [ToolbarButton](../mui-base-ui/base-ui-react-toolbarbutton.md) |
| 0.26 | 1 | [ToolbarRoot](../mui-base-ui/base-ui-react-toolbarroot.md) |
| 0.27 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.27 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.27 | 1 | [ScrollAreaScrollbar](../mui-base-ui/base-ui-react-scrollareascrollbar.md) |
| 0.27 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.27 | 2 | [NavigationMenuLink](../mui-base-ui/base-ui-react-navigationmenulink.md), [ToolbarInput](../mui-base-ui/base-ui-react-toolbarinput.md) |
| 0.27 | 1 | [FixedHolder](../react-component-table/rc-component-table-fixedholder.md) |
| 0.28 | 1 | [TabsList](../mui-base-ui/base-ui-react-tabslist.md) |
| 0.28 | 1 | [SelectItem](../mui-base-ui/base-ui-react-selectitem.md) |
| 0.28 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |
| 0.28 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.29 | 1 | [Actions](../ant-design-x/ant-design-x-actions.md) |
| 0.29 | 2 | [FieldsetRoot](../mui-base-ui/base-ui-react-fieldsetroot.md), [ToolbarGroup](../mui-base-ui/base-ui-react-toolbargroup.md) |
| 0.29 | 1 | [NumberFieldScrubArea](../mui-base-ui/base-ui-react-numberfieldscrubarea.md) |
| 0.29 | 1 | [ComboboxGroup](../mui-base-ui/base-ui-react-comboboxgroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/Tooltip.js`
- Read on 2026-12-02
- Fingerprint `0ab68f9fa5f1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
