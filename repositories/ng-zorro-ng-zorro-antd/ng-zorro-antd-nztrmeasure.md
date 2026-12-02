---
component: NG-ZORRO/ng-zorro-antd#components/table/src/table/tr-measure.component.ts:NzTrMeasure
name: NzTrMeasure
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 67.43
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
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 17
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
  - interaction-tests
  - loading-state-handling
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - angular/components#fesm2022/table.mjs:CdkFooterRow
  - angular/components#fesm2022/table.mjs:CdkHeaderRow
  - angular/components#fesm2022/table.mjs:CdkRow
  - tusen-ai/naive-ui#src/table/src/Tr.tsx:Tr
  - huntabyte/bits-ui#docs/src/lib/components/ui/table/table-row.svelte:TableRow
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e333dcf8f03e
---

# NzTrMeasure

[← all components](../../README.md) · 67.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTrMeasure
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTrMeasure"]{1.000, 1.000, 0.000, 0.308, 0.875, 0.938, 1.000, 0.000, 0.400, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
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
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: listOfMeasureColumn, onListOfAutoWidth. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
tr
└─ td
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTrMeasure
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTrMeasure: [0.93, 0.50] radius: 8, color: #1a7f37
    CdkFooterRow +2 tied: [0.82, 0.31]
    Tr · naive-ui: [0.42, 0.59]
    TableRow +1 tied: [0.21, 0.10]
    DatePickerSpreadPropsTest +1 tied: [0.19, 0.49]
    DateRangeFieldSpreadPropsTest +2 tied: [0.19, 0.47]
    RatingGroupDemoCustom: [0.18, 0.23]
    RootCmp: [0.11, 0.33]
    NzListItemAction: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 3 | [CdkFooterRow](../angular-components/angular-cdk-cdkfooterrow.md), [CdkHeaderRow](../angular-components/angular-cdk-cdkheaderrow.md), [CdkRow](../angular-components/angular-cdk-cdkrow.md) |
| 0.32 | 1 | [Tr · naive-ui](../tusen-ai-naive-ui/naive-ui-tr.md) |
| 0.34 | 2 | [TableRow](../huntabyte-bits-ui/docs-tablerow.md), [Tr · docs](../huntabyte-bits-ui/docs-tr.md) |
| 0.34 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.34 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.34 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.35 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.35 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.35 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.35 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.35 | 1 | [TableHeaderRowRenderer](../leboncoin-spark-web/spark-ui-components-tableheaderrowrenderer.md) |
| 0.36 | 1 | [SelectViewportTest](../sveltejs-kit/tests-selectviewporttest.md) |
| 0.36 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.36 | 1 | [Td](../tusen-ai-naive-ui/naive-ui-td.md) |
| 0.36 | 7 | [CalendarDemo](../huntabyte-bits-ui/docs-calendardemo.md), [CalendarDemoMax](../huntabyte-bits-ui/docs-calendardemomax.md), [CalendarDemoSelects](../huntabyte-bits-ui/docs-calendardemoselects.md), [PaginationDemo](../huntabyte-bits-ui/docs-paginationdemo.md), [PinInputDemo](../huntabyte-bits-ui/docs-pininputdemo.md), [RatingGroupDemo](../huntabyte-bits-ui/docs-ratinggroupdemo.md) and 1 more |
| 0.36 | 2 | [IllustrationContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md), [IllustrationContent · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-illustrationcontent.md) |
| 0.36 | 2 | [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md), [Dist · @vitejs/plugin-vue](../vitejs-vite-plugin-vue/vitejs-plugin-vue-dist.md) |
| 0.36 | 1 | [TrackScrollJank](../leboncoin-spark-android/spark-catalog-trackscrolljank.md) |
| 0.36 | 1 | [Projects](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.36 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.36 | 1 | [FileUploadPreviewImageViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewimageviewer.md) |
| 0.36 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.36 | 1 | [NotificationEnvironment](../tusen-ai-naive-ui/naive-ui-notificationenvironment.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/table/tr-measure.component.ts`
- Read on 2026-12-02
- Fingerprint `e333dcf8f03e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
