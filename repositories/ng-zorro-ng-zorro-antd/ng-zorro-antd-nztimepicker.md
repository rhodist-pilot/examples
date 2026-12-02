---
component: NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker.component.ts:NzTimePicker
name: NzTimePicker
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@wenqi73"
ownerSource: codeowners
version: 22.2.1
score: 68.38
dimensions:
  accessibility: 0.6316
  api-design: 0.7733
  code-quality: 0.8877
  composition: 0.5
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.2449
  resilience: 0.4033
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 22
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - labels-from-page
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
  - NG-ZORRO/ng-zorro-antd#components/date-picker/date-picker.component.ts:NzDatePicker
  - NG-ZORRO/ng-zorro-antd#components/tree-select/tree-select.component.ts:NzTreeSelect
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
  - NG-ZORRO/ng-zorro-antd#components/switch/switch.component.ts:NzSwitch
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c11290284df8
---

# NzTimePicker

[← all components](../../README.md) · 68.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@wenqi73](https://github.com/wenqi73) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTimePicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTimePicker"]{0.632, 1.000, 0.773, 0.000, 0.800, 0.245, 0.888, 1.000, 0.403, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 6 | 63%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 5 | 24%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 89% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 31 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzId, nzSize, nzStatus, nzVariant, nzHourStep, nzMinuteStep, nzSecondStep, nzClearText, nzNowText, nzOkText, nzPopupClassName, nzPlaceHolder, nzAddOn, nzDefaultOpenValue, nzDisabledHours, nzDisabledMinutes, nzDisabledSeconds, nzFormat, nzOpen, nzUse12Hours, nzSuffixIcon, onNzOpenChange, nzHideDisabledOptions, nzAllowEmpty, nzDisabled, nzAutoFocus, nzBackdrop, nzInputReadOnly, nzPrefix, nzNeedConfirm, nzPlacement. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 195999 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 2% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 30214 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Keyboard operability | Accessibility | 33% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 33% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Dependency weight | Performance | 35% | The component delivers little code from outside its own repository. | The component delivers 184.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 17 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 68% | The component is small enough to read in one sitting. | The component is 494 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 5 deep: 3 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-time-picker
├─ span                              when nzPrefix is true
├─ div
│  ├─ input                          onFocus onBlur
│  ├─ span
│  │  ├─ nz-icon
│  │  └─ nz-form-item-feedback-icon  when hasFeedback is true and status is true
│  └─ span                           when nzAllowEmpty is true and nzDisabled is false and value is true
│     └─ nz-icon                     aria-label="(dynamic)"
└─ div                               conditionally
   └─ div
      └─ div
         └─ nz-time-picker-panel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-time-picker** — Interactive, with no accessible name.
- (!) **nz-time-picker** — Responds to pointer input but not to the keyboard.
- (~) **nz-time-picker** — Rhodist could not tell what kind of element \<nz-time-picker> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-form-item-feedback-icon** — Rhodist could not tell what kind of element \<nz-form-item-feedback-icon> is.
- (!) **span** — Interactive, with no accessible name.
- (!) **span** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-time-picker-panel** — Rhodist could not tell what kind of element \<nz-time-picker-panel> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTimePicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTimePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    NzDatePicker: [0.82, 0.60]
    NzTreeSelect: [0.50, 0.38]
    NzSlider: [0.34, 0.26]
    NzSwitch: [0.30, 0.53]
    NzSubMenu: [0.27, 0.68]
    NzCascaderOption: [0.19, 0.68]
    NzButton: [0.10, 0.90]
    NzCheckbox: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |
| 0.43 | 1 | [NzTreeSelect](ng-zorro-antd-nztreeselect.md) |
| 0.45 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.45 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.46 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.47 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.48 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.48 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.49 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.50 | 1 | [NzCascader](ng-zorro-antd-nzcascader.md) |
| 0.50 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.50 | 1 | [WaRating](../shoelace-style-webawesome/awesome-me-webawesome-warating.md) |
| 0.50 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.50 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.51 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.51 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.51 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.52 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.52 | 1 | [NzNotification](ng-zorro-antd-nznotification.md) |
| 0.52 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.52 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.52 | 1 | [NzSelect](ng-zorro-antd-nzselect.md) |
| 0.52 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.52 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.52 | 1 | [NzRadio](ng-zorro-antd-nzradio.md) |
| 0.52 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.52 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.52 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.52 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.52 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.52 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.52 | 1 | [ScrollingList](../leboncoin-spark-web/spark-ui-components-scrollinglist.md) |
| 0.52 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.52 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.53 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.53 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.53 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.53 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.53 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.53 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |

## Where these numbers came from

- Source: `components/time-picker/time-picker.component.ts`
- Read on 2026-12-02
- Fingerprint `c11290284df8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
