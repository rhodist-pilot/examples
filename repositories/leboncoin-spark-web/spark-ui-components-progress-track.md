---
component: leboncoin/spark-web#packages/components/src/progress/ProgressTrack.tsx:Progress.Track
name: Progress.Track
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 69.03
dimensions:
  accessibility: null
  api-design: 0.25
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.6979
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/alert-dialog/AlertDialogPortal.tsx:AlertDialog.Portal
  - leboncoin/spark-web#packages/components/src/dialog/DialogPortal.tsx:Dialog.Portal
  - leboncoin/spark-web#packages/components/src/drawer/DrawerPortal.tsx:Drawer.Portal
  - leboncoin/spark-web#packages/components/src/input/InputLeadingIcon.tsx:InputGroup.LeadingIcon
  - leboncoin/spark-web#packages/components/src/input/InputTrailingIcon.tsx:InputGroup.TrailingIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 59a703383332
---

# Progress.Track

[← all components](../../README.md) · 69.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Progress.Track
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Progress.Track"]{1.000, 0.250, 0.563, 0.700, 0.698, 0.947, 0.635, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 3 of 5 | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: className. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BaseProgress.Track
└─ ProgressIndicator
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BaseProgress.Track | `@base-ui/react/progress` | _not audited_ |
| [ProgressIndicator](spark-ui-components-progressindicator.md) | `./ProgressIndicator` | 71.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yProgress](spark-a11yprogress.md) | 59.5 |

## How it compares

```mermaid
quadrantChart
    title Progress.Track
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Progress.Track: [0.93, 0.50] radius: 8, color: #1a7f37
    AlertDialog.Portal +4 tied: [0.82, 0.51]
    PurePanel: [0.45, 0.83]
    Menu.Separator: [0.39, 0.90]
    Carousel.NextButton +1 tied: [0.30, 0.56]
    CheckboxLabel: [0.29, 0.84]
    RadioButton: [0.11, 0.62]
    ComboboxPortal +5 tied: [0.08, 0.48]
    NzGraphDefs: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.07 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.07 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.08 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.08 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.10 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.10 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.10 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.11 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.11 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.11 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.11 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.11 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.11 | 1 | [NavigationMenuList](../mui-base-ui/base-ui-react-navigationmenulist.md) |
| 0.11 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.11 | 1 | [ComboboxChips](../mui-base-ui/base-ui-react-comboboxchips.md) |
| 0.11 | 1 | [Table.Cell](spark-ui-components-table-cell.md) |
| 0.11 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.11 | 1 | [NzFormItemFeedbackIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.11 | 1 | [ToolbarLink](../mui-base-ui/base-ui-react-toolbarlink.md) |
| 0.11 | 5 | [AvatarRoot](../mui-base-ui/base-ui-react-avatarroot.md), [ComboboxChip](../mui-base-ui/base-ui-react-comboboxchip.md), [ComboboxRow](../mui-base-ui/base-ui-react-comboboxrow.md), [MenuGroupPlain](../mui-base-ui/base-ui-react-menugroupplain.md), [SelectGroup](../mui-base-ui/base-ui-react-selectgroup.md) |
| 0.11 | 1 | [LoadingButton](../ant-design-x/ant-design-x-loadingbutton.md) |
| 0.11 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/progress/ProgressTrack.tsx`
- Read on 2026-12-02
- Fingerprint `59a703383332`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
