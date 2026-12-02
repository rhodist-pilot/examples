---
component: leboncoin/spark-web#packages/components/src/link-box/LinkBoxRaised.tsx:LinkBox.Raised
name: LinkBox.Raised
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 77.92
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 0.6354
  documentation: 0.75
  i18n: null
  performance: 0.7315
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - usage-examples
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/popover/PurePanel.tsx:PurePanel
  - tailwindlabs/headlessui#packages/@headlessui-react/src/internal/portal-force-root.tsx:ForcePortalRoot
  - huntabyte/bits-ui#docs/src/lib/components/ui/table/table-caption.svelte:TableCaption
  - ant-design/ant-design#components/spin/Indicator/index.tsx:Indicator
  - mui/base-ui#combobox/list/ComboboxList.mjs:ComboboxList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3ca32cb5f969
---

# LinkBox.Raised

[← all components](../../README.md) · 77.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title LinkBox.Raised
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["LinkBox.Raised"]{1.000, 0.667, 0.750, 0.700, 0.732, 1.000, 0.635, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 75% |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 73% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Slot
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Slot](spark-ui-components-slot.md) | `../slot` | 77.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yLinkBox](spark-a11ylinkbox.md) | 58.3 |
| [A11yCard](spark-a11ycard.md) | 59.7 |

## How it compares

```mermaid
quadrantChart
    title LinkBox.Raised
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    LinkBox.Raised: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel · antd: [0.82, 0.50]
    ForcePortalRoot: [0.22, 0.36]
    TableCaption: [0.22, 0.10]
    Indicator: [0.21, 0.25]
    ComboboxList: [0.13, 0.26]
    AlertDialog.Portal +4 tied: [0.10, 0.36]
    Button.Group: [0.09, 0.45]
    Menu.SubMenu: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-popover-purepanel-purepanel.md) |
| 0.15 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.15 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.15 | 1 | [Indicator](../ant-design-ant-design/antd-indicator.md) |
| 0.16 | 1 | [ComboboxList](../mui-base-ui/base-ui-react-comboboxlist.md) |
| 0.16 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.16 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.16 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.16 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.16 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.17 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.17 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.17 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.17 | 1 | [NavigationMenuViewport](../mui-base-ui/base-ui-react-navigationmenuviewport.md) |
| 0.17 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.17 | 2 | [DialogProvider](spark-ui-components-dialogprovider.md), [DrawerProvider](spark-ui-components-drawerprovider.md) |
| 0.17 | 1 | [SparkButtonImage](../leboncoin-spark-ios/sparkcomponentbutton-sparkbuttonimage.md) |
| 0.17 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.17 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.17 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.17 | 1 | [Table.Cell](spark-ui-components-table-cell.md) |
| 0.18 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.18 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.18 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.18 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.18 | 1 | [PurePanel · antd](../ant-design-ant-design/antd-components-popconfirm-purepanel-purepanel.md) |
| 0.18 | 8 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md), [NzFormSplit](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformsplit.md) and 2 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/link-box/LinkBoxRaised.tsx`
- Read on 2026-12-02
- Fingerprint `3ca32cb5f969`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
