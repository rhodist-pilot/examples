---
component: NG-ZORRO/ng-zorro-antd#components/table/src/table/table.component.ts:NzTable
name: NzTable
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 61.97
dimensions:
  accessibility: null
  api-design: 0.7462
  code-quality: 0.9044
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2767
  resilience: 0.3795
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - interaction-tests
  - loading-state-handling
  - pluralization
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/pagination/pagination.component.ts:NzPagination
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 390673c67a54
---

# NzTable

[← all components](../../README.md) · 62.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTable
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTable"]{1.000, 0.746, 0.000, 0.308, 0.277, 0.904, 1.000, 0.000, 0.380, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 28%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 38%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 39 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTableLayout, nzShowTotal, nzItemRender, nzTitle, nzFooter, nzNoResult, nzPageSizeOptions, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualForTrackBy, nzLoadingDelay, nzPageIndex, nzPageSize, nzTotal, nzWidthConfig, nzData, nzCustomColumn, nzPaginationPosition, nzScroll, noDataVirtualHeight, nzPaginationType, nzFrontPagination, nzTemplateMode, nzShowPagination, nzLoading, nzOuterBordered, nzLoadingIndicator, nzBordered, nzSize, nzShowSizeChanger, nzHideOnSinglePage, nzShowQuickJumper, nzSimple, onNzPageSizeChange, onNzPageIndexChange, onNzQueryParams, onNzCurrentPageDataChange, onNzCustomColumnChange. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 363253 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 51864 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 64% | Every input declares its type. | Add types to every public input. Untyped: nzPageSizeOptions, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzLoadingDelay, nzPageIndex, nzPageSize, nzTotal, noDataVirtualHeight, nzFrontPagination, nzTemplateMode, nzShowPagination, nzLoading, nzOuterBordered. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

9 elements, nested 4 deep: 0 interactive, 6 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-table
├─ nz-spin
│  └─ div
│     ├─ nz-table-title-footer   when nzTitle is true
│     ├─ nz-table-inner-scroll   when scrollY is true or scrollX is true
│     ├─ nz-table-inner-default  when scrollY is false and scrollX is false
│     └─ nz-table-title-footer   when nzFooter is true
├─ nz-pagination                 when nzShowPagination is true and data.length is true
└─ ng-content                    slot: default  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-table** — Rhodist could not tell what kind of element \<nz-table> is.
- (~) **nz-spin** — Rhodist could not tell what kind of element \<nz-spin> is.
- (~) **nz-table-title-footer** — Rhodist could not tell what kind of element \<nz-table-title-footer> is.
- (~) **nz-table-inner-scroll** — Rhodist could not tell what kind of element \<nz-table-inner-scroll> is.
- (~) **nz-table-inner-default** — Rhodist could not tell what kind of element \<nz-table-inner-default> is.
- (~) **nz-table-title-footer** — Rhodist could not tell what kind of element \<nz-table-title-footer> is.
- (~) **nz-pagination** — Rhodist could not tell what kind of element \<nz-pagination> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTable: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPagination: [0.82, 0.58]
    NzUpload: [0.71, 0.43]
    NzOptionItem: [0.53, 0.58]
    NzColorPicker: [0.34, 0.61]
    NzSlider: [0.17, 0.49]
    NzCheckList: [0.16, 0.74]
    NzSubMenu: [0.12, 0.90]
    NzGraph: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.40 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.43 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.45 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.47 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.48 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.48 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.49 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.49 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.49 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.49 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.50 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.50 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.50 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.50 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.50 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.50 | 1 | [NzTableInnerScroll](ng-zorro-antd-nztableinnerscroll.md) |
| 0.51 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.51 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.52 | 1 | [Cascader](../ant-design-ant-design/antd-cascader.md) |
| 0.52 | 1 | [NzThAddOn](ng-zorro-antd-nzthaddon.md) |
| 0.52 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.52 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.52 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.52 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.52 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.52 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.52 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.52 | 1 | [Anchor](../ant-design-ant-design/antd-anchor.md) |
| 0.52 | 1 | [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) |
| 0.53 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.53 | 1 | [Form](../ant-design-ant-design/antd-form.md) |
| 0.53 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.53 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.53 | 1 | [Layout.Sider](../ant-design-ant-design/antd-layout-sider.md) |
| 0.53 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.53 | 1 | [Masonry](../ant-design-ant-design/antd-masonry.md) |
| 0.53 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.53 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.53 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |

## Where these numbers came from

- Source: `components/table/src/table/table.component.ts`
- Read on 2026-12-02
- Fingerprint `390673c67a54`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
