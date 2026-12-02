---
component: NG-ZORRO/ng-zorro-antd#components/carousel/carousel.component.ts:NzCarousel
name: NzCarousel
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 73.22
dimensions:
  accessibility: 1
  api-design: 0.9002
  code-quality: 0.8392
  composition: 1
  dependencies: 1
  documentation: 0.022
  i18n: 0
  performance: 0.5952
  resilience: 0.3692
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - state-coverage
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter.component.ts:NzTableFilter
  - NG-ZORRO/ng-zorro-antd#components/time-picker/time-picker-panel.component.ts:NzTimePickerPanel
  - NG-ZORRO/ng-zorro-antd#components/transfer/transfer.component.ts:NzTransfer
  - NG-ZORRO/ng-zorro-antd#components/page-header/page-header.component.ts:NzPageHeader
  - NG-ZORRO/ng-zorro-antd#components/date-picker/calendar-footer.component.ts:CalendarFooter
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 99a832114893
---

# NzCarousel

[← all components](../../README.md) · 73.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzCarousel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzCarousel"]{1.000, 1.000, 0.900, 0.022, 0.538, 0.595, 0.839, 1.000, 0.000, 0.369, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 2%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 84% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 37%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 8% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDotRender, nzEffect, nzEnableSwipe, nzDots, nzAutoPlay, nzAutoPlaySpeed, nzTransitionSpeed, nzLoop, nzArrows, nzDotPosition, onNzBeforeChange, onNzAfterChange. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 10 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 45% | Raw bundle is 64699 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 5 deep: 4 interactive, 4 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-carousel
├─ div
│  ├─ button            name "prev"  ·  when nzArrows is true  ·  aria-label="prev"
│  ├─ div
│  │  └─ div
│  │     └─ ng-content  slot: default
│  ├─ button            name "next"  ·  when nzArrows is true  ·  aria-label="next"
│  └─ ul                when nzDots is true
│     └─ li
└─ button               text from computed  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-carousel** — Rhodist could not tell what kind of element \<nz-carousel> is.
- (!) **li** — Interactive, with no accessible name.
- (!) **li** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzCarousel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzCarousel: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTableFilter: [0.82, 0.32]
    NzTimePickerPanel: [0.56, 0.59]
    NzTransfer: [0.35, 0.54]
    NzPageHeader: [0.26, 0.28]
    CalendarFooter: [0.22, 0.90]
    NzCronExpressionPreview: [0.19, 0.22]
    NzMention: [0.08, 0.29]
    NzTabs: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.41 | 1 | [NzTableFilter](ng-zorro-antd-nztablefilter.md) |
| 0.43 | 1 | [NzTimePickerPanel](ng-zorro-antd-nztimepickerpanel.md) |
| 0.45 | 1 | [NzTransfer](ng-zorro-antd-nztransfer.md) |
| 0.46 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.46 | 1 | [CalendarFooter](ng-zorro-antd-calendarfooter.md) |
| 0.46 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.47 | 1 | [NzMention](ng-zorro-antd-nzmention.md) |
| 0.47 | 1 | [NzTabs](ng-zorro-antd-nztabs.md) |
| 0.48 | 1 | [NzImagePreview](ng-zorro-antd-nzimagepreview.md) |
| 0.48 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.48 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.48 | 1 | [NzDrawer](ng-zorro-antd-nzdrawer.md) |
| 0.48 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.48 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.49 | 1 | [NzTabNavOperation](ng-zorro-antd-nztabnavoperation.md) |
| 0.49 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.49 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.49 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.49 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.49 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.49 | 1 | [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) |
| 0.49 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.49 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.50 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.50 | 1 | [NzPaginationSimple](ng-zorro-antd-nzpaginationsimple.md) |
| 0.50 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.50 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.50 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.50 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.50 | 1 | [NzInputNumber](ng-zorro-antd-nzinputnumber.md) |
| 0.50 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.50 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.50 | 1 | [NzModalFooter](ng-zorro-antd-nzmodalfooter.md) |
| 0.50 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.50 | 1 | [NzInputWrapper](ng-zorro-antd-nzinputwrapper.md) |
| 0.51 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.51 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.51 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.51 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.51 | 1 | [NzSplitterBar](ng-zorro-antd-nzsplitterbar.md) |

## Where these numbers came from

- Source: `components/carousel/carousel.component.ts`
- Read on 2026-12-02
- Fingerprint `99a832114893`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
