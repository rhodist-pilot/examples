---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/theming-icon.ts:ThemingIcon
name: ThemingIcon
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 69.26
dimensions:
  accessibility: 0.5625
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - image-name
  - semantic-elements
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/_internal/loading/src/Loading.tsx:Loading
  - NG-ZORRO/ng-zorro-antd#components/empty/partial/simple.ts:NzEmptySimple
  - vendor/chart-kit#dist/index.js:Sparkline
  - NG-ZORRO/ng-zorro-antd#components/graph/graph-minimap.component.ts:NzGraphMinimap
  - NG-ZORRO/ng-zorro-antd#components/empty/partial/default.ts:NzEmptyDefault
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 02146db8821c
---

# ThemingIcon

[← all components](../../README.md) · 69.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ThemingIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["ThemingIcon"]{0.563, 1.000, 1.000, 0.100, 0.000, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 4 | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
theming-icon           role="img"
└─ :svg:svg
   └─ :svg:g
      └─ :svg:g
         └─ :svg:path
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **theming-icon** — Image with no alternative text.
- (~) **:svg:svg** — Rhodist could not tell what kind of element <:svg:svg> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:g** — Rhodist could not tell what kind of element <:svg:g> is.
- (~) **:svg:path** — Rhodist could not tell what kind of element <:svg:path> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ThemingIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ThemingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Loading: [0.82, 0.63]
    NzEmptySimple: [0.76, 0.54]
    Sparkline: [0.73, 0.32]
    NzGraphMinimap: [0.70, 0.64]
    NzEmptyDefault: [0.57, 0.54]
    DialogPortal: [0.32, 0.22]
    NzGraphDefs: [0.13, 0.90]
    Carousel.NextButton +1 tied: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.16 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.16 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.16 | 1 | [NzGraphMinimap](ng-zorro-antd-nzgraphminimap.md) |
| 0.16 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.17 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.18 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.18 | 2 | [Carousel.NextButton](../leboncoin-spark-web/spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](../leboncoin-spark-web/spark-ui-components-carousel-prevbutton.md) |
| 0.18 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.18 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.18 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.19 | 4 | [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md), [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md), [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md), [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) |
| 0.19 | 1 | [Img](../huntabyte-bits-ui/docs-img.md) |
| 0.20 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.20 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.20 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.20 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.20 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.20 | 10 | [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md), [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md), [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md), [AddressBookIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbookicon.md), [AddressBookTabs](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbooktabs.md), [AddressBookTabsIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbooktabsicon.md) and 4 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 10. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/fixed-widgets/theming-icon.ts`
- Read on 2026-12-02
- Fingerprint `02146db8821c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
