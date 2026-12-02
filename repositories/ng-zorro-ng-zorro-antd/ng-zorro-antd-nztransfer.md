---
component: NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
name: NzTransfer
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@Ricbet"
ownerSource: codeowners
version: 22.2.1
score: 73.05
dimensions:
  accessibility: 1
  api-design: 0.7399
  code-quality: 0.9213
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0.8
  performance: 0.3298
  resilience: 0.2956
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer-list.component.ts:NzTransferList
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list-content.component.ts:NzCheckListContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 39ddb5afdc67
---

# NzTransfer

[← all components](../../README.md) · 73.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@Ricbet](https://github.com/Ricbet) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTransfer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTransfer"]{1.000, 1.000, 0.740, 0.000, 0.600, 0.330, 0.921, 1.000, 0.800, 0.296, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 74% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 5 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 30%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 23 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDisabled, nzDataSource, nzTitles, nzOperations, nzListStyle, nzShowSelectAll, nzItemUnit, nzItemsUnit, nzCanMove, nzRenderList, nzRender, nzFooter, nzShowSearch, nzFilterOption, nzSearchPlaceholder, nzNotFoundContent, nzTargetKeys, nzSelectedKeys, nzStatus, nzOneWay, onNzChange, onNzSearchChange, onNzSelectChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 226662 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 35658 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

17 elements, nested 4 deep: 4 interactive, 8 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-transfer
├─ nz-transfer-list
├─ div               when dir is not 'rtl'
│  ├─ button         when nzOneWay is false
│  │  ├─ nz-icon
│  │  └─ span        text from prop  ·  when nzOperations[1] is true
│  └─ button
│     ├─ nz-icon
│     └─ span        text from prop  ·  when nzOperations[0] is true
├─ div               when dir is 'rtl'
│  ├─ button
│  │  ├─ nz-icon
│  │  └─ span        text from prop  ·  when nzOperations[0] is true
│  └─ button         when nzOneWay is false
│     ├─ nz-icon
│     └─ span        text from prop  ·  when nzOperations[1] is true
└─ nz-transfer-list
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-transfer** — Rhodist could not tell what kind of element \<nz-transfer> is.
- (~) **nz-transfer-list** — Rhodist could not tell what kind of element \<nz-transfer-list> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-transfer-list** — Rhodist could not tell what kind of element \<nz-transfer-list> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTransfer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTransfer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFilter: [0.82, 0.35]
    NzUpload: [0.59, 0.10]
    NzCarousel: [0.44, 0.53]
    NzTransferList: [0.36, 0.40]
    NzCheckListContent: [0.29, 0.43]
    NzHashCode: [0.12, 0.34]
    NzUploadList: [0.12, 0.45]
    NzColorPicker: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.43 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.44 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.45 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.46 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.46 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.47 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.47 | 1 | [NzUploadList](ng-zorro-antd-nzuploadlist.md) |
| 0.47 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.48 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.48 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.48 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.49 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.49 | 1 | [NzModalFooter](ng-zorro-antd-nzmodalfooter.md) |
| 0.49 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.49 | 1 | [NzTabs](ng-zorro-antd-nztabs.md) |
| 0.49 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.49 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.49 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.50 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.50 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.50 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.50 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.50 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.50 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.50 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.50 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.50 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.51 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.51 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.51 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.51 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.52 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.52 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.52 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.52 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.52 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.52 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.52 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.52 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.52 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |

## Where these numbers came from

- Source: `components/transfer/transfer.component.ts`
- Read on 2026-12-02
- Fingerprint `39ddb5afdc67`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
