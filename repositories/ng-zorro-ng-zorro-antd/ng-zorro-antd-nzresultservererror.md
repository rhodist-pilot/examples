---
component: NG-ZORRO/ng-zorro-antd#components/result/partial/server-error.component.ts:NzResultServerError
name: NzResultServerError
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 69.23
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9954
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.7565
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - state-coverage
  - test-existence
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/result/partial/not-found.ts:NzResultNotFound
  - NG-ZORRO/ng-zorro-antd#components/result/partial/unauthorized.ts:NzResultUnauthorized
  - NG-ZORRO/ng-zorro-antd#components/empty/partial/default.ts:NzEmptyDefault
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-minimap.component.ts:NzGraphMinimap
  - NG-ZORRO/ng-zorro-antd#components/empty/partial/simple.ts:NzEmptySimple
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e0a95b676d71
---

# NzResultServerError

[← all components](../../README.md) · 69.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzResultServerError
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzResultServerError"]{1.000, 1.000, 0.000, 0.000, 0.756, 0.995, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 76% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

69 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
:svg:svg
├─ :svg:defs
│  ├─ :svg:path
│  └─ :svg:path
└─ :svg:g
   ├─ :svg:g
   │  ├─ :svg:mask
   │  └─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:mask
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   ├─ :svg:path
   └─ :svg:path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:defs** — Rhodist could not tell what kind of element <:svg:defs> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:mask** — Rhodist could not tell what kind of element <:svg:mask> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:mask** — Rhodist could not tell what kind of element <:svg:mask> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzResultServerError
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzResultServerError: [0.93, 0.50] radius: 8, color: #1a7f37
    NzResultNotFound: [0.82, 0.52]
    NzResultUnauthorized: [0.74, 0.52]
    NzEmptyDefault: [0.31, 0.55]
    NzGraphMinimap: [0.28, 0.64]
    NzEmptySimple: [0.20, 0.55]
    DialogPortal: [0.10, 0.22]
    NzGraphDefs: [0.09, 0.90]
    RadioButton: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 1 | [NzResultNotFound](ng-zorro-antd-nzresultnotfound.md) |
| 0.03 | 1 | [NzResultUnauthorized](ng-zorro-antd-nzresultunauthorized.md) |
| 0.15 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.16 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.18 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.20 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.21 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.21 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.21 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.21 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.21 | 1 | [Card](../tusen-ai-naive-ui/naive-ui-card.md) |
| 0.22 | 2 | [Carousel.NextButton](../leboncoin-spark-web/spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](../leboncoin-spark-web/spark-ui-components-carousel-prevbutton.md) |
| 0.22 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.23 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.23 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.23 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.23 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.23 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.23 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.23 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.23 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.23 | 10 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 4 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 10. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/result/partial/server-error.component.ts`
- Read on 2026-12-02
- Fingerprint `e0a95b676d71`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
