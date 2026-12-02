---
component: NG-ZORRO/ng-zorro-antd#components/rate/rate.component.ts:NzRate
name: NzRate
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 69.11
dimensions:
  accessibility: null
  api-design: 0.9857
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.4
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/slider/slider.component.ts:NzSlider
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list.component.ts:NzCheckList
  - NG-ZORRO/ng-zorro-antd#components/splitter/splitter.component.ts:NzSplitter
  - NG-ZORRO/ng-zorro-antd#components/timeline/timeline.component.ts:NzTimeline
  - NG-ZORRO/ng-zorro-antd#components/color-picker/color-picker.component.ts:NzColorPicker
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: ca320ceeee9c
---

# NzRate

[← all components](../../README.md) · 69.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzRate
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRate"]{1.000, 0.986, 0.000, 0.569, 0.595, 0.917, 1.000, 0.000, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 99% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzAllowClear, nzAllowHalf, nzDisabled, nzAutoFocus, nzCharacter, nzCount, nzTooltips, onNzOnBlur, onNzOnFocus, onNzOnHoverChange, onNzOnKeyDown. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 7 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 2% | Raw bundle is 91149 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul         onKeydown
└─ li
   └─ div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzRate
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzRate: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSlider: [0.82, 0.10]
    NzCheckList: [0.29, 0.56]
    NzSplitter: [0.22, 0.61]
    NzTimeline: [0.18, 0.38]
    NzColorPicker: [0.12, 0.36]
    NzCronExpression: [0.10, 0.45]
    NzCodeEditor: [0.08, 0.22]
    NzOptionItem: [0.08, 0.16]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.44 | 1 | [NzSlider](ng-zorro-antd-nzslider.md) |
| 0.47 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.48 | 1 | [NzSplitter](ng-zorro-antd-nzsplitter.md) |
| 0.48 | 1 | [NzTimeline](ng-zorro-antd-nztimeline.md) |
| 0.48 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.48 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.48 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.49 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.49 | 1 | [NzListItemActions](ng-zorro-antd-nzlistitemactions.md) |
| 0.49 | 1 | [NzPagination](ng-zorro-antd-nzpagination.md) |
| 0.49 | 1 | [NzSegmented](ng-zorro-antd-nzsegmented.md) |
| 0.49 | 1 | [List](../tusen-ai-naive-ui/naive-ui-list.md) |
| 0.50 | 1 | [NzAutocomplete](ng-zorro-antd-nzautocomplete.md) |
| 0.50 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.50 | 2 | [ListContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-listcontent.md), [ListContent · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-listcontent.md) |
| 0.50 | 1 | [NzUpload](ng-zorro-antd-nzupload.md) |
| 0.51 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.51 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.51 | 1 | [FocusScope](../radix-ui-primitives/radix-ui-react-focus-scope-focusscope.md) |
| 0.51 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.51 | 1 | [NzCarousel](ng-zorro-antd-nzcarousel.md) |
| 0.51 | 1 | [NzAnchor](ng-zorro-antd-nzanchor.md) |
| 0.51 | 1 | [NzGraph](ng-zorro-antd-nzgraph.md) |
| 0.51 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.51 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.52 | 1 | [FixedWidgets](ng-zorro-antd-fixedwidgets.md) |
| 0.52 | 1 | [NzAffix](ng-zorro-antd-nzaffix.md) |
| 0.52 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.52 | 1 | [NzCronExpressionPreview](ng-zorro-antd-nzcronexpressionpreview.md) |
| 0.52 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.52 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.52 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.52 | 1 | [NzCalendar](ng-zorro-antd-nzcalendar.md) |
| 0.52 | 1 | [NzListItem](ng-zorro-antd-nzlistitem.md) |
| 0.53 | 1 | [NgAntdColorPicker](ng-zorro-antd-ngantdcolorpicker.md) |
| 0.53 | 1 | [NzCard](ng-zorro-antd-nzcard.md) |
| 0.53 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.53 | 1 | [CatalogTabs](../leboncoin-spark-android/spark-catalog-catalogtabs.md) |
| 0.53 | 1 | [ContributorsList](ng-zorro-antd-contributorslist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/rate/rate.component.ts`
- Read on 2026-12-02
- Fingerprint `ca320ceeee9c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
