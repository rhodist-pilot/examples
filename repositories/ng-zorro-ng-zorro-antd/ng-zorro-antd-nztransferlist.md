---
component: NG-ZORRO/ng-zorro-antd#components/transfer/transfer-list.component.ts:NzTransferList
name: NzTransferList
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@Ricbet"
ownerSource: codeowners
version: 22.2.1
score: 69.72
dimensions:
  accessibility: 0.8077
  api-design: 0.7786
  code-quality: 0.9
  composition: 0.6
  dependencies: 1
  documentation: 0
  i18n: 0.5334
  performance: 0.337
  resilience: 0.52
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 21
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - form-integration
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - pluralization
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
  - NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker-panel.component.ts:NzTimePickerPanel
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination-simple.component.ts:NzPaginationSimple
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression-preview.component.ts:NzCronExpressionPreview
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 7f1d9c57ef84
---

# NzTransferList

[← all components](../../README.md) · 69.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@Ricbet](https://github.com/Ricbet) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTransferList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTransferList"]{0.808, 1.000, 0.779, 0.000, 0.600, 0.337, 0.900, 1.000, 0.533, 0.520, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 | 81% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 78% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 53% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 52% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 20 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: direction, titleText, showSelectAll, dataSource, itemUnit, itemsUnit, filter, oneWay, disabled, showSearch, searchPlaceholder, notFoundContent, filterOption, renderList, render, footer, onHandleSelectAll, onHandleSelect, onFilterChange, onMoveToLeft. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 207407 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 33347 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 67% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/transfer/transfer-list.component.ts:258` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

21 elements, nested 6 deep: 3 interactive, 10 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-transfer-list
├─ div
│  ├─ label                when showSelectAll is true and oneWay is false
│  ├─ span
│  │  └─ span              text from computed
│  └─ span                 text from prop  ·  when titleText is true
├─ div
│  ├─ div                  when showSearch is true
│  │  └─ nz-input-wrapper
│  │     ├─ nz-icon
│  │     └─ input
│  ├─ div                  when renderList is true
│  ├─ ul                   when stat.shownCount is greater than 0
│  │  └─ li
│  │     ├─ label          when oneWay is false
│  │     ├─ span           text from prop  ·  when render is false
│  │     └─ div            when render is false
│  │        └─ nz-icon
│  └─ div                  when stat.shownCount is at most 0
│     └─ nz-embed-empty
└─ div                     when footer is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-transfer-list** — Rhodist could not tell what kind of element \<nz-transfer-list> is.
- (~) **nz-input-wrapper** — Rhodist could not tell what kind of element \<nz-input-wrapper> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **li** — Responds to pointer input but not to the keyboard.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-embed-empty** — Rhodist could not tell what kind of element \<nz-embed-empty> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTransferList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTransferList: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFilter: [0.82, 0.36]
    NzTransfer: [0.51, 0.78]
    NzTimePickerPanel: [0.33, 0.90]
    NzPaginationSimple: [0.25, 0.77]
    NzCronExpressionPreview: [0.16, 0.39]
    NzTableSelection: [0.12, 0.34]
    NzCarousel: [0.08, 0.87]
    NzColorFormat: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.46 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.48 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.49 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.50 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.51 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.51 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.51 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.52 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.52 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.52 | 1 | [NzPaginationOptions](ng-zorro-antd-nzpaginationoptions.md) |
| 0.53 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.53 | 1 | [NzUploadList](ng-zorro-antd-nzuploadlist.md) |
| 0.54 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.54 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.54 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.54 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.54 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.55 | 1 | [NzCascader](ng-zorro-antd-nzcascader.md) |
| 0.55 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.55 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.56 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.56 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |
| 0.56 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.56 | 1 | [DateRangePopup](ng-zorro-antd-daterangepopup.md) |
| 0.57 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.57 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.57 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.57 | 1 | [NzCalendarHeader](ng-zorro-antd-nzcalendarheader.md) |
| 0.57 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.57 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.58 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.58 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.58 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.58 | 1 | [NzTableInnerScroll](ng-zorro-antd-nztableinnerscroll.md) |
| 0.58 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.58 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.58 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.58 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.59 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |

## Where these numbers came from

- Source: `components/transfer/transfer-list.component.ts`
- Read on 2026-12-02
- Fingerprint `7f1d9c57ef84`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
