---
component: shoelace-style/webawesome#packages/webawesome/src/components/comparison/comparison.ts:WaComparison
name: WaComparison
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 73.84
dimensions:
  accessibility: 0.8
  api-design: 1
  code-quality: 0.8792
  composition: 1
  dependencies: 0.5
  documentation: 0.2857
  i18n: 0
  performance: 0.1667
  resilience: 1
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - locale-aware-formatting
  - no-known-vulnerabilities
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/date-picker/src/panel/date.tsx:Date
  - tusen-ai/naive-ui#src/date-picker/src/panel/month.tsx:Month
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaAvatar
  - tusen-ai/naive-ui#src/date-picker/src/panel/monthrange.tsx:Monthrange
  - tusen-ai/naive-ui#src/date-picker/src/panel/datetime.tsx:Datetime
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 6c9467a225c6
---

# WaComparison

[← all components](../../README.md) · 73.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaComparison
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaComparison"]{0.800, 1.000, 1.000, 0.286, 0.700, 0.167, 0.879, 0.500, 0.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 88% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 137394 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 28576 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  └─ slot        slot: before
└─ div
   └─ slot        slot: after
div               onKeydown
└─ div            role="scrollbar"  ·  aria-valuenow="(dynamic)"  ·  aria-valuemin="0"  ·  aria-valuemax="100"  ·  aria-controls="comparison"
   └─ slot        slot: handle
      └─ wa-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaComparison
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaComparison: [0.93, 0.50] radius: 8, color: #1a7f37
    Date: [0.82, 0.15]
    Month: [0.31, 0.28]
    NzListItemMetaAvatar: [0.29, 0.38]
    Monthrange: [0.26, 0.10]
    Datetime: [0.25, 0.35]
    TransferHeader: [0.15, 0.29]
    DatePicker: [0.15, 0.27]
    ScrollAreaScrollbarShared: [0.08, 0.14]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [Date](../tusen-ai-naive-ui/naive-ui-date.md) |
| 0.35 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.35 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.35 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.35 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.36 | 1 | [TransferHeader](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferheader-transferheader.md) |
| 0.36 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.36 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.36 | 1 | [Daterange](../tusen-ai-naive-ui/naive-ui-daterange.md) |
| 0.36 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.36 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.36 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.36 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.36 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.36 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.37 | 1 | [NzAutocompleteOptgroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzautocompleteoptgroup.md) |
| 0.37 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.37 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-generic-avatargroup-avatargroup.md) |
| 0.37 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.37 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.37 | 1 | [CardToggle](../huntabyte-bits-ui/docs-cardtoggle.md) |
| 0.37 | 1 | [WaSplitPanel](awesome-me-webawesome-wasplitpanel.md) |
| 0.37 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.37 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.37 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.37 | 1 | [CommandGroupItems](../huntabyte-bits-ui/bits-ui-commandgroupitems.md) |
| 0.37 | 1 | [WaScroller](awesome-me-webawesome-wascroller.md) |
| 0.37 | 1 | [AspectRatio](../huntabyte-bits-ui/bits-ui-aspectratio.md) |
| 0.38 | 1 | [Clear](../tusen-ai-naive-ui/naive-ui-clear.md) |
| 0.38 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.38 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.38 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.38 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.38 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.38 | 1 | [Datetimerange](../tusen-ai-naive-ui/naive-ui-datetimerange.md) |
| 0.38 | 1 | [ProgressIcon](../ant-design-ant-design/antd-progressicon.md) |
| 0.38 | 1 | [NzNotificationContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nznotificationcontainer.md) |
| 0.38 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.38 | 1 | [DividerSeparatorUIView](../leboncoin-spark-ios/spark-dividerseparatoruiview.md) |
| 0.38 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/comparison/comparison.ts`
- Read on 2026-12-02
- Fingerprint `6c9467a225c6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
