---
component: leboncoin/spark-web#packages/components/src/carousel/CarouselNextButton.tsx:Carousel.NextButton
name: Carousel.NextButton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 70.65
dimensions:
  accessibility: 1
  api-design: 0.25
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.3811
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 14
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
  - small-bundle
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/carousel/CarouselPrevButton.tsx:Carousel.PrevButton
  - ant-design/ant-design#components/tour/PurePanel.tsx:PurePanel
  - leboncoin/spark-web#packages/components/src/menu/MenuSeparator.tsx:Menu.Separator
  - leboncoin/spark-web#packages/components/src/progress/ProgressTrack.tsx:Progress.Track
  - leboncoin/spark-web#packages/components/src/checkbox/CheckboxLabel.tsx:CheckboxLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 24a5737697c3
---

# Carousel.NextButton

[← all components](../../README.md) · 70.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Carousel.NextButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Carousel.NextButton"]{1.000, 1.000, 0.250, 0.563, 0.700, 0.381, 0.947, 0.635, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 38%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'aria-label', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 48383 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: aria-label. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
IconButton                aria-label="(dynamic)"
└─ Icon
   └─ ArrowVerticalRight
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ArrowVerticalRight](spark-ui-icons-arrowverticalright.md) | `@spark-ui/icons/ArrowVerticalRight` | 61.9 |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| [IconButton](spark-ui-components-iconbutton.md) | `../icon-button` | 72.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [OneSlidePerMove](spark-oneslidepermove.md) | 65.7 |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | 65.7 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Carousel.NextButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Carousel.NextButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    PurePanel: [0.82, 0.82]
    Menu.Separator: [0.46, 0.90]
    Progress.Track: [0.37, 0.42]
    CheckboxLabel: [0.31, 0.83]
    RadioButton: [0.15, 0.56]
    ComboboxPortal +5 tied: [0.11, 0.40]
    DialogPortal: [0.09, 0.21]
    NzGraphDefs: [0.08, 0.76]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.06 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.08 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.08 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.08 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.09 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.10 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.10 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.10 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.10 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.10 | 1 | [NzEmptySimple](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzemptysimple.md) |
| 0.11 | 1 | [NzFormItemFeedbackIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.11 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.11 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.11 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.11 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.11 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.11 | 1 | [NzEmptyDefault](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzemptydefault.md) |
| 0.12 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.12 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.12 | 1 | [NzGraphMinimap](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphminimap.md) |
| 0.12 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.12 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.13 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.13 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.13 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.13 | 1 | [Skeleton.Circle](spark-ui-components-skeleton-circle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/carousel/CarouselNextButton.tsx`
- Read on 2026-12-02
- Fingerprint `24a5737697c3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
