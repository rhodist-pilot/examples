---
component: NG-ZORRO/ng-zorro-antd#components/modal/modal-confirm-container.component.ts:NzModalConfirmContainer
name: NzModalConfirmContainer
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 79.2
dimensions:
  accessibility: 0.8111
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.3102
  resilience: 1
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - focus-management
  - import-hygiene
  - input-documentation
  - light-dependencies
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-container.component.ts:NzModalContainer
  - tailwindlabs/headlessui#playgrounds/vue/src/components/dialog/slide-over.vue:SlideOver
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-item.component.ts:NzPaginationItem
  - NG-ZORRO/ng-zorro-antd#components/popconfirm/popconfirm.ts:NzPopconfirm
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-footer.component.ts:NzModalFooter
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 99eaa8be167b
---

# NzModalConfirmContainer

[← all components](../../README.md) · 79.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzModalConfirmContainer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzModalConfirmContainer"]{0.811, 1.000, 1.000, 0.000, 0.769, 0.310, 0.938, 1.000, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 8 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 5 | 31%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onCancelTriggered, onOkTriggered. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 156351 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 27% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 25164 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 28% | The component delivers little code from outside its own repository. | The component delivers 253.2 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Semantic elements | Accessibility | 60% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Button names | Accessibility | 67% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

15 elements, nested 8 deep: 4 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-modal-confirm-container  role="dialog"
└─ div                      role="document"
   └─ div
      ├─ button             when config.nzClosable is true
      └─ div
         └─ div
            ├─ div
            │  ├─ nz-icon
            │  ├─ span
            │  │  └─ span
            │  └─ div
            │     └─ div    when isStringContent is true
            └─ div
               ├─ button    text from prop  ·  when config.nzCancelText is provided
               └─ button    text from prop  ·  when config.nzOkText is provided
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-modal-confirm-container** — Interactive, with no accessible name.
- (!) **nz-modal-confirm-container** — Responds to pointer input but not to the keyboard.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzModalConfirmContainer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzModalConfirmContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzModalContainer: [0.82, 0.39]
    SlideOver: [0.25, 0.22]
    NzPaginationItem: [0.25, 0.50]
    NzPopconfirm: [0.21, 0.29]
    NzModalFooter: [0.13, 0.50]
    NzModalClose: [0.13, 0.59]
    TooltipDemoControlledTriggerId: [0.13, 0.10]
    FocusTrap: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [NzModalContainer](ng-zorro-antd-nzmodalcontainer.md) |
| 0.44 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.44 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.45 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.46 | 1 | [NzModalFooter](ng-zorro-antd-nzmodalfooter.md) |
| 0.46 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.46 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.46 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.47 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.47 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.47 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.47 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.47 | 1 | [TabsInDialog](../tailwindlabs-headlessui/playground-vue-tabsindialog.md) |
| 0.47 | 5 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [QuarterHeader](ng-zorro-antd-quarterheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |
| 0.47 | 1 | [Overlay](../ant-design-ant-design/antd-components-popconfirm-purepanel-overlay.md) |
| 0.47 | 2 | [MenuWithFloatingUi](../tailwindlabs-headlessui/playground-vue-menuwithfloatingui.md), [MenuWithPopper](../tailwindlabs-headlessui/playground-vue-menuwithpopper.md) |
| 0.47 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.47 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.47 | 1 | [Banner](../acme-design-system/fixture-feature-rhodist-ignore-banner.md) |
| 0.47 | 1 | [App](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.48 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.48 | 1 | [Footer](ng-zorro-antd-footer.md) |
| 0.48 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.48 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.48 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.48 | 1 | [DialogTest](../sveltejs-kit/tests-dialogtest.md) |
| 0.48 | 1 | [AlertDialogTest](../sveltejs-kit/tests-alertdialogtest.md) |
| 0.48 | 1 | [CollapsibleHiddenUntilFoundTest](../sveltejs-kit/tests-collapsiblehiddenuntilfoundtest.md) |
| 0.48 | 1 | [ToolbarTest](../sveltejs-kit/tests-toolbartest.md) |
| 0.48 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.48 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.48 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/modal/modal-confirm-container.component.ts`
- Read on 2026-12-02
- Fingerprint `99eaa8be167b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
