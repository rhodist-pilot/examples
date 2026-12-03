---
component: NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
name: NzSlider
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 61.61
dimensions:
  accessibility: null
  api-design: 0.851
  code-quality: 0.8556
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.3467
  security: 1
  testing: 0.3692
  token-compliance: 1
  versioning: 1
findings: 21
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
  - interaction-tests
  - loading-state-handling
  - locale-aware-formatting
  - pluralization
  - small-files
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/cron-expression/cron-expression.component.ts:NzCronExpression
  - NG-ZORRO/ng-zorro-antd#components/slider/handle.component.ts:NzSliderHandle
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
  - NG-ZORRO/ng-zorro-antd#components/space/space.component.ts:NzSpace
  - NG-ZORRO/ng-zorro-antd#components/float-button/float-button-top.component.ts:NzFloatButtonTop
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 8d58e6326211
---

# NzSlider

[← all components](../../README.md) · 61.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSlider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSlider"]{1.000, 0.851, 0.000, 0.369, 0.595, 0.856, 1.000, 0.000, 0.347, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 85% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 37%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 86% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 35%, below threshold |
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
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDisabled, nzDots, nzIncluded, nzRange, nzVertical, nzReverse, nzDefaultValue, nzMarks, nzMax, nzMin, nzStep, nzTooltipVisible, nzTooltipPlacement, nzTipFormatter, onNzOnAfterChange. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 63% | The component is small enough to read in one sitting. | The component is 520 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 104775 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-slider            onKeydown
├─ div
├─ nz-slider-track
├─ nz-slider-step    when marksArray is true
├─ nz-slider-handle
└─ nz-slider-marks   when marksArray is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-slider** — Rhodist could not tell what kind of element \<nz-slider> is.
- (~) **nz-slider-track** — Rhodist could not tell what kind of element \<nz-slider-track> is.
- (~) **nz-slider-step** — Rhodist could not tell what kind of element \<nz-slider-step> is.
- (~) **nz-slider-handle** — Rhodist could not tell what kind of element \<nz-slider-handle> is.
- (~) **nz-slider-marks** — Rhodist could not tell what kind of element \<nz-slider-marks> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    NzCronExpression: [0.82, 0.81]
    NzSliderHandle: [0.46, 0.86]
    NzCheckList: [0.45, 0.90]
    NzSpace: [0.42, 0.81]
    NzFloatButtonTop: [0.36, 0.72]
    NzInputOtp: [0.28, 0.89]
    NzOptionItem: [0.11, 0.55]
    NzColorPicker: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.35 | 1 | [NzSliderHandle](ng-zorro-antd-nzsliderhandle.md) |
| 0.35 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.35 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.36 | 1 | [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) |
| 0.36 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.37 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.38 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.38 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.38 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.38 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.39 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.39 | 1 | [NzSubMenu](ng-zorro-antd-nzsubmenu.md) |
| 0.39 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.39 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |
| 0.39 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.39 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.39 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |
| 0.40 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.40 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.40 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.40 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.40 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.40 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.40 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.40 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.40 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.40 | 1 | [NzGraphEdge](ng-zorro-antd-nzgraphedge.md) |
| 0.41 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.41 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.41 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.41 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.41 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.41 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.41 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.41 | 1 | [Row](../ant-design-ant-design/antd-components-grid-row-row.md) |
| 0.41 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.41 | 1 | [NzAvatar](ng-zorro-antd-nzavatar.md) |
| 0.41 | 1 | [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) |
| 0.41 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |

## Where these numbers came from

- Source: `components/slider/slider.component.ts`
- Read on 2026-12-02
- Fingerprint `8d58e6326211`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
