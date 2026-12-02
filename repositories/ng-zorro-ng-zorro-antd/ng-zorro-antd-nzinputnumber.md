---
component: NG-ZORRO/ng-zorro-antd#components/input-number/input-number.component.ts:NzInputNumber
name: NzInputNumber
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 71.18
dimensions:
  accessibility: 0.8461
  api-design: 0.7721
  code-quality: 0.8098
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.4245
  resilience: 0.3125
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 21
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - light-dependencies
  - loading-state-handling
  - locale-aware-formatting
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
  - NG-ZORRO/ng-zorro-antd#components/input/input-wrapper.component.ts:NzInputWrapper
  - NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker.component.ts:NzTimePicker
  - NG-ZORRO/ng-zorro-antd#components/page-header/page-header.component.ts:NzPageHeader
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 781d8a0d4885
---

# NzInputNumber

[← all components](../../README.md) · 71.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzInputNumber
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzInputNumber"]{0.846, 1.000, 0.772, 0.000, 0.800, 0.424, 0.810, 1.000, 0.000, 0.313, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 8 | 85% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 5 | 42%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 81% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 31%, below threshold |
| Composition & Integration | 0.05 | 50% | 4 of 4 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzSize, nzPlaceHolder, nzStatus, nzVariant, nzStep, nzMin, nzMax, nzPrecision, nzParser, nzFormatter, nzDisabled, nzReadOnly, nzAutoFocus, nzKeyboard, nzControls, nzChangeOnWheel, nzPrefix, nzSuffix, nzAddonBefore, nzAddonAfter, onNzBlur, onNzFocus, onNzOnStep. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 128802 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Keyboard operability | Accessibility | 33% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 33% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 51% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 20195 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 54% | The component delivers little code from outside its own repository. | The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Input defaults | API Design | 57% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| File size | Code Quality | 58% | The component is small enough to read in one sitting. | The component is 553 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/input-number/input-number.component.ts:579` | `no-unused-expressions` | error | Expected expression to be used |
| `components/input-number/input-number.component.ts:583` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

22 elements, nested 5 deep: 3 interactive, 10 shown only under a condition, and 6 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-input-number                   onKeydown
├─ div                            conditionally
│  ├─ div                         when hasAddonBefore is true
│  │  └─ ng-content               slot: nzInputAddonBefore
│  └─ div                         when hasAddonAfter is true
│     └─ ng-content               slot: nzInputAddonAfter
├─ div                            conditionally
├─ span                           when hasPrefix is true
│  └─ ng-content                  slot: nzInputPrefix
├─ span                           when hasSuffix is true
│  ├─ ng-content                  slot: nzInputSuffix
│  └─ nz-form-item-feedback-icon  when hasFeedback is true and finalStatus is true
├─ div                            conditionally
├─ div                            when nzControls is true
│  ├─ span                        role="button"  ·  aria-disabled="(dynamic)"
│  │  └─ ng-content               slot: nzInputNumberUpIcon
│  │     └─ nz-icon
│  └─ span                        role="button"  ·  aria-disabled="(dynamic)"
│     └─ ng-content               slot: nzInputNumberDownIcon
│        └─ nz-icon
└─ div                            conditionally
   └─ input                       role="spinbutton"  ·  aria-valuemin="(dynamic)"  ·  aria-valuemax="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-input-number** — Rhodist could not tell what kind of element \<nz-input-number> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzInputNumber
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzInputNumber: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputWrapper: [0.82, 0.90]
    NzTimePicker: [0.49, 0.25]
    NzPageHeader: [0.48, 0.34]
    NzTransfer: [0.45, 0.67]
    NzCarousel: [0.43, 0.77]
    NzDatePicker: [0.38, 0.50]
    WaCarousel: [0.17, 0.87]
    NzCollapsePanel: [0.08, 0.42]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.46 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.49 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.49 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.50 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.50 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.50 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |
| 0.53 | 1 | [WaCarousel](../shoelace-style-webawesome/awesome-me-webawesome-wacarousel.md) |
| 0.54 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.54 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.54 | 1 | [WaZoomableFrame](../shoelace-style-webawesome/awesome-me-webawesome-wazoomableframe.md) |
| 0.54 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.54 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.55 | 1 | [NzTypography](ng-zorro-antd-nztypography.md) |
| 0.55 | 1 | [WaRating](../shoelace-style-webawesome/awesome-me-webawesome-warating.md) |
| 0.56 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.56 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.56 | 1 | [WaStep](../shoelace-style-webawesome/awesome-me-webawesome-wastep.md) |
| 0.56 | 1 | [NzCodeBox](ng-zorro-antd-nzcodebox.md) |
| 0.56 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.56 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.56 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.57 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.57 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.57 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.57 | 1 | [NzTabs](ng-zorro-antd-nztabs.md) |
| 0.57 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.57 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.57 | 1 | [NzTdAddOn](ng-zorro-antd-nztdaddon.md) |
| 0.58 | 1 | [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) |
| 0.58 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.58 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.58 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.58 | 1 | [NzTransferList](ng-zorro-antd-nztransferlist.md) |
| 0.58 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.58 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.58 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.58 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.59 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.59 | 1 | [WaCopyButton](../shoelace-style-webawesome/awesome-me-webawesome-wacopybutton.md) |
| 0.59 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |

## Where these numbers came from

- Source: `components/input-number/input-number.component.ts`
- Read on 2026-12-02
- Fingerprint `781d8a0d4885`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
