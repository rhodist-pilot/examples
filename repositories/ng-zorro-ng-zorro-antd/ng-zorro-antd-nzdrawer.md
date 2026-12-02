---
component: NG-ZORRO/ng-zorro-antd#components/drawer/drawer.component.ts:NzDrawer
name: NzDrawer
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 69.32
dimensions:
  accessibility: 0.8421
  api-design: 0.7524
  code-quality: 0.8963
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5487
  resilience: 0.3542
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 22
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - keyboard-operability
  - light-dependencies
  - loading-state-handling
  - semantic-elements
  - small-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/alert/alert.component.ts:NzAlert
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
  - NG-ZORRO/ng-zorro-antd#components/menu/submenu.component.ts:NzSubMenu
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
  - NG-ZORRO/ng-zorro-antd#components/upload/upload.component.ts:NzUpload
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: db7c3d076437
---

# NzDrawer

[← all components](../../README.md) · 69.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzDrawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzDrawer"]{0.842, 1.000, 0.752, 0.000, 0.569, 0.549, 0.896, 1.000, 0.354, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 6 | 84% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 75% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 55%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 7 | 90% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 35%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 25 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzContent, nzCloseIcon, nzClosable, nzMaskClosable, nzMask, nzCloseOnNavigation, nzNoAnimation, nzKeyboard, nzTitle, nzExtra, nzFooter, nzPlacement, nzSize, nzMaskStyle, nzBodyStyle, nzWrapClassName, nzWidth, nzHeight, nzZIndex, nzOffsetX, nzOffsetY, nzVisible, onNzOnViewInit, onNzOnClose, onNzVisibleChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Bundle size | Performance | 23% | The component's built code stays within the organization's budget for its category. | Raw bundle is 77970 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 28% | The component delivers little code from outside its own repository. | The component delivers 253.2 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 13 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Keyboard operability | Accessibility | 50% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| File size | Code Quality | 67% | The component is small enough to read in one sitting. | The component is 498 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

13 elements, nested 8 deep: 2 interactive, 7 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                           conditionally
├─ div                        when nzMask is true and isOpen is true
└─ div
   └─ div
      └─ div
         ├─ div               when nzTitle is true or nzClosable is true
         │  ├─ div
         │  │  ├─ button      name "Close"  ·  when nzClosable is true  ·  aria-label="Close"
         │  │  │  └─ nz-icon
         │  │  └─ div         when nzTitle is true
         │  └─ div            when nzExtra is true
         ├─ div
         └─ div               when nzFooter is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzDrawer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAlert: [0.82, 0.90]
    NzCarousel: [0.26, 0.64]
    NzSubMenu: [0.22, 0.62]
    NzColorPicker: [0.18, 0.38]
    NzUpload: [0.13, 0.23]
    CalendarFooter: [0.13, 0.86]
    NzFloatButton: [0.11, 0.49]
    NzCodeEditor: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.48 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.48 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.49 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.49 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.49 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.49 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.50 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.50 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.50 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.50 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.50 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.50 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.50 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.51 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.51 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.51 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.51 | 1 | [NzTable](ng-zorro-antd-nztable.md) |
| 0.51 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.52 | 1 | [NzTabs](ng-zorro-antd-nztabs.md) |
| 0.52 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.52 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.52 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |
| 0.52 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.52 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.53 | 1 | [NzDatePicker](ng-zorro-antd-nzdatepicker.md) |
| 0.53 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.53 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.53 | 1 | [NzModalFooter](ng-zorro-antd-nzmodalfooter.md) |
| 0.53 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.53 | 1 | [SparkCard](../leboncoin-spark-ios/sparkcomponentcard-sparkcard.md) |
| 0.53 | 1 | [NzNotification](ng-zorro-antd-nznotification.md) |
| 0.53 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.53 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.53 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.54 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.54 | 1 | [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) |
| 0.54 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.54 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.54 | 1 | [DateRangePopup](ng-zorro-antd-daterangepopup.md) |

## Where these numbers came from

- Source: `components/drawer/drawer.component.ts`
- Read on 2026-12-02
- Fingerprint `db7c3d076437`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
