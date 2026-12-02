---
component: NG-ZORRO/ng-zorro-antd#components/date-picker/date-picker.component.ts:NzDatePicker
name: NzDatePicker
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 71.17
dimensions:
  accessibility: 0.7692
  api-design: 0.8014
  code-quality: 0.7773
  composition: 0.7
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.2373
  resilience: 0.3788
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 20
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - light-dependencies
  - loading-state-handling
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker.component.ts:NzTimePicker
  - NG-ZORRO/ng-zorro-antd#components/tree-select/tree-select.component.ts:NzTreeSelect
  - NG-ZORRO/ng-zorro-antd#components/input-number/input-number.component.ts:NzInputNumber
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9c64b7a6a72a
---

# NzDatePicker

[← all components](../../README.md) · 71.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzDatePicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzDatePicker"]{0.769, 1.000, 0.801, 0.000, 0.831, 0.237, 0.777, 1.000, 0.379, 0.700, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 4 | 77%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 1 of 5 | 24%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 78% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 70% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 35 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzInline, nzAllowClear, nzAutoFocus, nzDisabled, nzInputReadOnly, nzOpen, nzDisabledDate, nzLocale, nzPlaceHolder, nzPopupStyle, nzDropdownClassName, nzSize, nzStatus, nzFormat, nzVariant, nzDateRender, nzDisabledTime, nzRenderExtraFooter, nzShowToday, nzMode, nzShowNow, nzRanges, nzDefaultPickerValue, nzSeparator, nzSuffixIcon, nzPrefix, nzBackdrop, nzId, nzPlacement, nzShowWeekNumber, onNzOnPanelChange, onNzOnCalendarChange, onNzOnOk, onNzOnOpenChange, nzShowTime. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 332893 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 47560 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 12% | The component is small enough to read in one sitting. | The component is 829 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 18 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

20 elements, nested 4 deep: 4 interactive, 12 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-date-picker
├─ div                            when nzPrefix is true
│  └─ nz-icon
├─ div                            when isRange is false
│  └─ input                       onFocus
├─ div                            when isRange is true
├─ div                            when isRange is true
│  └─ span
│     └─ nz-icon                  when nzSeparator is false
├─ div                            when isRange is true
├─ input                          conditionally  ·  onFocus
├─ div                            conditionally
├─ span                           when showClear is true
│  └─ ng-content                  slot: nzDatePickerClearIcon
│     └─ nz-icon
├─ span                           conditionally
│  ├─ nz-icon
│  └─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
└─ div                            conditionally
   └─ date-range-popup
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-date-picker** — Responds to pointer input but not to the keyboard.
- (~) **nz-date-picker** — Rhodist could not tell what kind of element \<nz-date-picker> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (~) **date-range-popup** — Rhodist could not tell what kind of element \<date-range-popup> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzDatePicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzDatePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimePicker: [0.82, 0.32]
    NzTreeSelect: [0.26, 0.10]
    NzInputNumber: [0.24, 0.50]
    NzColorPicker: [0.19, 0.10]
    NzTransfer: [0.15, 0.62]
    NzDrawer: [0.13, 0.38]
    NzSubMenu: [0.10, 0.66]
    NzSwitch: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.50 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.50 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.51 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.52 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.53 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.53 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.54 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.54 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.54 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.54 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.54 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.54 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.55 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.55 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.55 | 1 | [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) |
| 0.55 | 1 | [NzCascader](ng-zorro-antd-nzcascader.md) |
| 0.56 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.56 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.56 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.56 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.56 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.56 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.57 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.57 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.57 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.57 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.57 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.57 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.57 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.57 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.57 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.58 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.58 | 1 | [WaRating](../shoelace-style-webawesome/awesome-me-webawesome-warating.md) |
| 0.58 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.58 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.58 | 1 | [NzHashCode](ng-zorro-antd-nzhashcode.md) |
| 0.59 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.59 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.59 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |

## Where these numbers came from

- Source: `components/date-picker/date-picker.component.ts`
- Read on 2026-12-02
- Fingerprint `9c64b7a6a72a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
