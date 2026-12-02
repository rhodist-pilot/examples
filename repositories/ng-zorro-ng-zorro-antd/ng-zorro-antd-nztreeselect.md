---
component: NG-ZORRO/ng-zorro-antd#components/tree-select/tree-select.component.ts:NzTreeSelect
name: NzTreeSelect
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 65.08
dimensions:
  accessibility: 0.6667
  api-design: 0.7677
  code-quality: 0.8148
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2264
  resilience: 0.561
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
  - import-hygiene
  - input-documentation
  - light-dependencies
  - loading-state-handling
  - pluralization
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker.component.ts:NzTimePicker
  - NG-ZORRO/ng-zorro-antd#components/cascader/cascader.component.ts:NzCascader
  - NG-ZORRO/ng-zorro-antd#components/select/select.component.ts:NzSelect
  - NG-ZORRO/ng-zorro-antd#components/date-picker/date-picker.component.ts:NzDatePicker
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8da13f8b049c
---

# NzTreeSelect

[← all components](../../README.md) · 65.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTreeSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTreeSelect"]{0.667, 1.000, 0.768, 0.000, 0.600, 0.226, 0.815, 1.000, 0.000, 0.561, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 1 of 5 | 23%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 81% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 56% |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 43 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzAllowClear, nzShowExpand, nzShowLine, nzDropdownMatchSelectWidth, nzCheckable, nzHideUnMatched, nzShowIcon, nzShowSearch, nzDisabled, nzAsyncData, nzMultiple, nzDefaultExpandAll, nzCheckStrictly, nzVirtualItemSize, nzVirtualMaxBufferPx, nzVirtualMinBufferPx, nzVirtualHeight, nzExpandedIcon, nzNotFoundContent, nzNodes, nzOpen, nzSize, nzVariant, nzPlaceHolder, nzDropdownStyle, nzDropdownClassName, nzBackdrop, nzStatus, nzPlacement, nzExpandedKeys, nzPrefix, nzSuffixIcon, nzDisplayWith, nzMaxTagCount, nzMaxTagPlaceholder, onNzOpenChange, onNzCleared, onNzRemoved, onNzExpandChange, onNzTreeClick, onNzTreeCheckboxChange, nzTreeTemplate. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 370478 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 52535 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency weight | Performance | 28% | The component delivers little code from outside its own repository. | The component delivers 255.3 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| File size | Code Quality | 32% | The component is small enough to read in one sitting. | The component is 709 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 20 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

21 elements, nested 6 deep: 1 interactive, 10 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-tree-select                       onKeydown
├─ div                               conditionally
│  ├─ nz-tree
│  └─ span                           when nzNodes is empty or isNotFound is true
│     └─ nz-embed-empty
└─ div
   ├─ div                            when nzPrefix is true
   ├─ span
   │  ├─ div                         when isMultiple is true
   │  │  ├─ div
   │  │  │  └─ nz-select-item
   │  │  ├─ div                      when selectedNodes.length is greater than nzMaxTagCount
   │  │  │  └─ nz-select-item
   │  │  └─ div
   │  │     └─ nz-select-search      onKeydown
   │  ├─ nz-select-search            when isMultiple is false  ·  onKeydown
   │  ├─ nz-select-item              when selectedNodes.length is 1 and isComposing is false and inputValue is ''
   │  └─ nz-select-placeholder       when nzPlaceHolder is true and selectedNodes is empty
   ├─ nz-select-arrow
   │  └─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
   └─ nz-select-clear                when nzAllowClear is true and nzDisabled is false and selectedNodes.length is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-tree-select** — Interactive, with no accessible name.
- (~) **nz-tree-select** — Rhodist could not tell what kind of element \<nz-tree-select> is.
- (~) **nz-tree** — Rhodist could not tell what kind of element \<nz-tree> is.
- (~) **nz-embed-empty** — Rhodist could not tell what kind of element \<nz-embed-empty> is.
- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (~) **nz-select-search** — Rhodist could not tell what kind of element \<nz-select-search> is.
- (~) **nz-select-search** — Rhodist could not tell what kind of element \<nz-select-search> is.
- (~) **nz-select-item** — Rhodist could not tell what kind of element \<nz-select-item> is.
- (~) **nz-select-placeholder** — Rhodist could not tell what kind of element \<nz-select-placeholder> is.
- (~) **nz-select-arrow** — Rhodist could not tell what kind of element \<nz-select-arrow> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (~) **nz-select-clear** — Rhodist could not tell what kind of element \<nz-select-clear> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTreeSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTreeSelect: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimePicker: [0.82, 0.71]
    NzCascader: [0.68, 0.40]
    NzSelect: [0.33, 0.10]
    NzDatePicker: [0.29, 0.88]
    NzSlider: [0.20, 0.28]
    NzUpload: [0.19, 0.17]
    NzSelectTopControl: [0.10, 0.46]
    NzColorPicker: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.43 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.45 | 1 | [NzCascader](ng-zorro-antd-nzcascader.md) |
| 0.49 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.50 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |
| 0.51 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.51 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.53 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.53 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.53 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.54 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.55 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.55 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.55 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.57 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.57 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.57 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.57 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.58 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.58 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.58 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.58 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.58 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.59 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.59 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.59 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.60 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.60 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.60 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.60 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.60 | 1 | [NzList](ng-zorro-antd-nzlist.md) |
| 0.60 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.60 | 1 | [NzDescriptions](ng-zorro-antd-nzdescriptions.md) |
| 0.60 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.60 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.60 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.60 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.60 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.60 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.60 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.60 | 1 | [WaRating](../shoelace-style-webawesome/awesome-me-webawesome-warating.md) |

## Where these numbers came from

- Source: `components/tree-select/tree-select.component.ts`
- Read on 2026-12-02
- Fingerprint `8da13f8b049c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
