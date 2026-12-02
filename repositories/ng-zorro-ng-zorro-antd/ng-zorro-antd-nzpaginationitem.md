---
component: NG-ZORRO/ng-zorro-antd#components/pagination/pagination-item.component.ts:NzPaginationItem
name: NzPaginationItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 79.25
dimensions:
  accessibility: 1
  api-design: 0.8889
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.5
  performance: 0.8555
  resilience: 1
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader-option.component.ts:NzCascaderOption
  - NG-ZORRO/ng-zorro-antd#components/date-picker/calendar-footer.component.ts:CalendarFooter
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-simple.component.ts:NzPaginationSimple
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu-title.component.ts:NzSubMenuTitle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5e60851ead7a
---

# NzPaginationItem

[← all components](../../README.md) · 79.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzPaginationItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzPaginationItem"]{1.000, 1.000, 0.889, 0.000, 0.569, 0.856, 0.938, 1.000, 0.500, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 86% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: active, locale, index, disabled, direction, type, itemRender, onDiffIndex, onGotoIndex. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: active, disabled, direction. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

15 elements, nested 4 deep: 3 interactive, 12 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
li
├─ a              text from prop  ·  when type is 'page'
├─ button         when type is not 'page' and type is 'prev'
│  ├─ nz-icon     when direction is 'rtl'
│  └─ nz-icon     when direction is not 'rtl'
├─ button         when type is not 'page' and type is not 'prev' and type is 'next'
│  ├─ nz-icon     when direction is 'rtl'
│  └─ nz-icon     when direction is not 'rtl'
└─ a              when type is not 'page' and type is not 'prev' and type is not 'next'
   └─ div
      ├─ nz-icon  when direction is 'rtl'
      ├─ nz-icon  when direction is not 'rtl'
      ├─ nz-icon  when direction is 'rtl'
      ├─ nz-icon  when direction is not 'rtl'
      └─ span     name "•••"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **li** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzPaginationItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzPaginationItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFilter: [0.82, 0.10]
    NzCascaderOption: [0.79, 0.30]
    CalendarFooter: [0.75, 0.60]
    NzPaginationSimple: [0.52, 0.28]
    NzSubMenuTitle: [0.47, 0.28]
    NzSelectItem: [0.38, 0.14]
    NzCheckListContent: [0.33, 0.20]
    NzModalConfirmContainer: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.41 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.41 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.42 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.42 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.43 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.43 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.44 | 1 | [NzModalConfirmContainer](ng-zorro-antd-nzmodalconfirmcontainer.md) |
| 0.46 | 1 | [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) |
| 0.46 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.46 | 1 | [NzTdAddOn](ng-zorro-antd-nztdaddon.md) |
| 0.47 | 1 | [NzNotification](ng-zorro-antd-nznotification.md) |
| 0.47 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.47 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.47 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [DialogTest](../sveltejs-kit/tests-dialogtest.md) |
| 0.47 | 1 | [AlertDialogTest](../sveltejs-kit/tests-alertdialogtest.md) |
| 0.47 | 1 | [ProgressTracker.Step](../leboncoin-spark-web/spark-ui-components-progresstracker-step.md) |
| 0.47 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.48 | 1 | [Overlay](../ant-design-ant-design/antd-components-popconfirm-purepanel-overlay.md) |
| 0.48 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.48 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.48 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.48 | 1 | [NzTimelineItem](ng-zorro-antd-nztimelineitem.md) |
| 0.49 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.49 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.49 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.49 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.49 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.49 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.49 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.49 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.49 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.49 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.49 | 1 | [CollapsibleHiddenUntilFoundTest](../sveltejs-kit/tests-collapsiblehiddenuntilfoundtest.md) |
| 0.49 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.49 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.49 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/pagination/pagination-item.component.ts`
- Read on 2026-12-02
- Fingerprint `5e60851ead7a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
