---
component: NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemActions
name: NzListItemActions
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 70.58
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.8754
  resilience: 0.4
  security: 1
  testing: 0.44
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
  - NG-ZORRO/ng-zorro-antd#components/tree-view/indent.ts:NzTreeNodeIndents
  - NG-ZORRO/ng-zorro-antd#components/table/src/addon/sorters.component.ts:NzTableSorters
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/contributors-list/contributors-list.component.ts:ContributorsList
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-indent.component.ts:NzTreeIndent
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Dims/DimsView.swift:DimsView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 51cb9882c627
---

# NzListItemActions

[← all components](../../README.md) · 70.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzListItemActions
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzListItemActions"]{1.000, 1.000, 0.000, 0.440, 0.875, 0.938, 1.000, 0.000, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActions. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ul
└─ li
   └─ em  when $last is false
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzListItemActions
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzListItemActions: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeNodeIndents: [0.82, 0.51]
    NzTableSorters: [0.38, 0.19]
    ContributorsList: [0.34, 0.26]
    NzTreeIndent: [0.31, 0.55]
    DimsView +2 tied: [0.30, 0.75]
    CommandRerenderTest: [0.23, 0.36]
    Ol · naive-ui +1 tied: [0.14, 0.54]
    CssVarsTable: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.29 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.29 | 1 | [ContributorsList](ng-zorro-antd-contributorslist.md) |
| 0.29 | 1 | [NzTreeIndent](ng-zorro-antd-nztreeindent.md) |
| 0.29 | 3 | [DimsView](../leboncoin-spark-ios/sparkdemo-dimsview.md), [ElevationView](../leboncoin-spark-ios/sparkdemo-elevationview.md), [LayoutView](../leboncoin-spark-ios/sparkdemo-layoutview.md) |
| 0.30 | 1 | [CommandRerenderTest](../sveltejs-kit/tests-commandrerendertest.md) |
| 0.31 | 2 | [Ol · naive-ui](../tusen-ai-naive-ui/naive-ui-ol.md), [Ul · naive-ui](../tusen-ai-naive-ui/naive-ui-ul.md) |
| 0.31 | 1 | [CssVarsTable](../huntabyte-bits-ui/docs-cssvarstable.md) |
| 0.32 | 1 | [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) |
| 0.32 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.32 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |
| 0.32 | 2 | [ListContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-listcontent.md), [ListContent · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-listcontent.md) |
| 0.32 | 1 | [Pagination.Ellipsis](../leboncoin-spark-web/spark-ui-components-pagination-ellipsis.md) |
| 0.32 | 1 | [TocTree](../huntabyte-bits-ui/docs-toctree.md) |
| 0.32 | 1 | [TooltipDemoDelayDuration](../huntabyte-bits-ui/docs-tooltipdemodelayduration.md) |
| 0.32 | 2 | [Ol · docs](../huntabyte-bits-ui/docs-ol.md), [Ul · docs](../huntabyte-bits-ui/docs-ul.md) |
| 0.33 | 1 | [AccordionDemoTransitions](../huntabyte-bits-ui/docs-accordiondemotransitions.md) |
| 0.33 | 2 | [NzSliderMarks](ng-zorro-antd-nzslidermarks.md), [NzSliderStep](ng-zorro-antd-nzsliderstep.md) |
| 0.33 | 1 | [DataAttrsTable](../huntabyte-bits-ui/docs-dataattrstable.md) |
| 0.33 | 1 | [ColorView](../leboncoin-spark-ios/sparkdemo-colorview.md) |
| 0.33 | 1 | [List](../tusen-ai-naive-ui/naive-ui-list.md) |
| 0.33 | 1 | [BorderView](../leboncoin-spark-ios/sparkdemo-borderview.md) |
| 0.33 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.33 | 2 | [ComboboxDemo](../huntabyte-bits-ui/docs-comboboxdemo.md), [ComboboxDemoAutoScrollDelay](../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) |
| 0.33 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.33 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.33 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.34 | 1 | [NzHighlight](ng-zorro-antd-nzhighlight.md) |
| 0.34 | 1 | [AccordionDemo](../huntabyte-bits-ui/docs-accordiondemo.md) |
| 0.34 | 1 | [NzSkeletonElementInput](ng-zorro-antd-nzskeletonelementinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/list-item-cell.ts`
- Read on 2026-12-02
- Fingerprint `51cb9882c627`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
