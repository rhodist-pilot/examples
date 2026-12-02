---
component: NG-ZORRO/ng-zorro-antd#components/tabs/tabs.component.ts:NzTabs
name: NzTabs
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 65.62
dimensions:
  accessibility: 0.7159
  api-design: 0.767
  code-quality: 0.9115
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.2487
  resilience: 0.3454
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 22
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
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
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
  - NG-ZORRO/ng-zorro-antd#components/drawer/drawer.component.ts:NzDrawer
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
  - NG-ZORRO/ng-zorro-antd#components/select/option-item.component.ts:NzOptionItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a8c260c6ddcf
---

# NzTabs

[← all components](../../README.md) · 65.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTabs
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzTabs"]{0.716, 1.000, 0.767, 0.000, 0.600, 0.249, 0.911, 1.000, 0.000, 0.345, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 7 | 72%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 1 of 5 | 25%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 91% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 35%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 22 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSelectedIndex, nzTabPosition, nzTabBarExtraContent, nzCanDeactivate, nzAddIcon, nzTabBarStyle, nzType, nzSize, nzAnimated, nzTabBarGutter, nzHideAdd, nzCentered, nzHideAll, nzLinkRouter, nzLinkExact, nzDestroyInactiveTabPane, nzIndicator, onNzSelectChange, onNzSelectedIndexChange, onNzTabListScroll, onNzClose, onNzAdd. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 200353 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 8% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 29159 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Semantic elements | Accessibility | 25% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Dependency weight | Performance | 27% | The component delivers little code from outside its own repository. | The component delivers 265.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 5 deep: 3 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-tabs
├─ nz-tabs-nav      when tabs.length is true or addable is true
│  └─ div
│     └─ div        role="tab"  ·  aria-disabled="(dynamic)"  ·  aria-selected="(dynamic)"  ·  aria-controls="(dynamic)"
│        └─ button  when tab.nzClosable is true and closable is true and tab.nzDisabled is false
└─ div
   └─ div
      └─ div        conditionally  ·  role="tabpanel"  ·  aria-labelledby="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tabs** — Rhodist could not tell what kind of element \<nz-tabs> is.
- (~) **nz-tabs-nav** — Rhodist could not tell what kind of element \<nz-tabs-nav> is.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **button** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTabs: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCarousel: [0.82, 0.90]
    NzTransfer: [0.63, 0.85]
    NzDrawer: [0.29, 0.67]
    NzColorPicker: [0.16, 0.48]
    NzOptionItem: [0.14, 0.44]
    NzCollapsePanel: [0.14, 0.72]
    NzUpload: [0.08, 0.23]
    NzFloatButton: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.47 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.49 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.52 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.53 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.53 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.53 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.53 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.53 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.54 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.54 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.54 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.54 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.54 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.54 | 1 | [NzTabNavBar](ng-zorro-antd-nztabnavbar.md) |
| 0.55 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.55 | 1 | [NzTimePicker](ng-zorro-antd-nztimepicker.md) |
| 0.55 | 1 | [NzModalFooter](ng-zorro-antd-nzmodalfooter.md) |
| 0.55 | 1 | [NzSplitterBar](ng-zorro-antd-nzsplitterbar.md) |
| 0.55 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.56 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.56 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.56 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.56 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.56 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.57 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.57 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.57 | 1 | [NzPaginationItem](ng-zorro-antd-nzpaginationitem.md) |
| 0.57 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.57 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.57 | 1 | [NzAlert](ng-zorro-antd-nzalert.md) |
| 0.57 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.57 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.57 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.57 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.57 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.57 | 1 | [NzCheckListContent](ng-zorro-antd-nzchecklistcontent.md) |
| 0.57 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.57 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.57 | 1 | [NzSelectTopControl](ng-zorro-antd-nzselecttopcontrol.md) |
| 0.57 | 1 | [NzQRCode](ng-zorro-antd-nzqrcode.md) |

## Where these numbers came from

- Source: `components/tabs/tabs.component.ts`
- Read on 2026-12-02
- Fingerprint `a8c260c6ddcf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
