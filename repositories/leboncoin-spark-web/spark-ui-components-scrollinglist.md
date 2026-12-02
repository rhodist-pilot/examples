---
component: leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingList.tsx:ScrollingList
name: ScrollingList
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 83.98
dimensions:
  accessibility: null
  api-design: 0.8393
  code-quality: 0.8944
  composition: 1
  dependencies: 0.6354
  documentation: 0.7292
  i18n: 1
  performance: 0.697
  resilience: 0.7778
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
  - import-hygiene
  - input-documentation
  - peer-dependency-correctness
  - small-dependency-tree
  - small-files
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/carousel/Carousel.tsx:Carousel
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - acme/design-system#feature-react-wrapper/src/Badge/Badge.tsx:Badge
  - leboncoin/spark-web#packages/components/src/menu/Menu.tsx:Menu
  - leboncoin/spark-web#packages/components/src/table/internal/TableRootWrapper.tsx:TableRootWrapper
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4e83b5ade0aa
---

# ScrollingList

[← all components](../../README.md) · 84.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollingList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollingList"]{1.000, 0.839, 0.729, 0.700, 0.697, 0.894, 0.635, 1.000, 0.778, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 84% |
| Documentation | 0.10 | 70% | 5 of 7 | 73% |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 6 of 8 | 89% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 78% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| File size | Code Quality | 50% | The component is small enough to read in one sitting. | The component is 602 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 8 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scrollBehavior, children, className. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ScrollingListContext
├─ div                text from prop
│  └─ children        text from prop  ·  slot: default
└─ span
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ScrollingListContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ScrollingList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollingList: [0.93, 0.50] radius: 8, color: #1a7f37
    Carousel · spark-ui/components: [0.82, 0.26]
    NzSpin: [0.61, 0.24]
    Badge · fixture/feature-react-wrapper: [0.52, 0.55]
    Menu: [0.42, 0.52]
    TableRootWrapper: [0.18, 0.10]
    Combobox +1 tied: [0.12, 0.16]
    Popover: [0.09, 0.48]
    Table.BulkBar: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Carousel · @spark-ui/components](spark-ui-components-carousel.md) |
| 0.28 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.28 | 1 | [Badge · @fixture/feature-react-wrapper](../acme-design-system/fixture-feature-react-wrapper-badge.md) |
| 0.29 | 1 | [Menu](spark-ui-components-menu.md) |
| 0.30 | 1 | [TableRootWrapper](spark-ui-components-tablerootwrapper.md) |
| 0.30 | 2 | [Combobox](spark-ui-components-combobox.md), [Dropdown](spark-ui-components-dropdown.md) |
| 0.30 | 1 | [Popover](spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.30 | 1 | [Table.BulkBar](spark-ui-components-table-bulkbar.md) |
| 0.30 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.31 | 1 | [NzStatistic](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzstatistic.md) |
| 0.31 | 1 | [FormItemLabel](../ant-design-ant-design/antd-formitemlabel.md) |
| 0.31 | 1 | [Pagination](spark-ui-components-pagination.md) |
| 0.32 | 1 | [Badge · antd](../ant-design-ant-design/antd-badge.md) |
| 0.32 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.32 | 1 | [Card](spark-ui-components-card.md) |
| 0.32 | 1 | [NzSpace](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspace.md) |
| 0.33 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.33 | 1 | [RatingDisplay](spark-ui-components-ratingdisplay.md) |
| 0.33 | 1 | [ToastProvider](spark-ui-components-toastprovider.md) |
| 0.33 | 1 | [Tree](../ant-design-ant-design/antd-tree.md) |
| 0.33 | 1 | [Select](spark-ui-components-select.md) |
| 0.33 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.34 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.34 | 1 | [SparkUIBadge](../leboncoin-spark-ios/spark-sparkuibadge.md) |
| 0.34 | 1 | [Avatar](spark-ui-components-avatar.md) |
| 0.34 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.34 | 1 | [ToastBar](../timolins-react-hot-toast/react-hot-toast-toastbar.md) |
| 0.34 | 1 | [Cell](../ant-design-ant-design/antd-cell.md) |
| 0.34 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.35 | 1 | [Carousel · antd](../ant-design-ant-design/antd-carousel.md) |
| 0.35 | 1 | [NzAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatar.md) |
| 0.35 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.35 | 1 | [Tabs](../ant-design-ant-design/antd-tabs.md) |
| 0.35 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.35 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.35 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.35 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.35 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.35 | 1 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/scrolling-list/ScrollingList.tsx`
- Read on 2026-12-02
- Fingerprint `4e83b5ade0aa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
