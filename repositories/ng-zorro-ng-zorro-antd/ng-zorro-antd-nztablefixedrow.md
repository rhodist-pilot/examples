---
component: NG-ZORRO/ng-zorro-antd#components/table/src/table/table-fixed-row.component.ts:NzTableFixedRow
name: NzTableFixedRow
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 71.9
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8754
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - loading-state-handling
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/table/src/Td.tsx:Td
  - NG-ZORRO/ng-zorro-antd#components/cdk/overflow/overflow-container.component.ts:NzOverflowContainer
  - huntabyte/bits-ui#docs/src/lib/components/ui/table/table-cell.svelte:TableCell
  - huntabyte/bits-ui#docs/src/lib/components/markdown/td.svelte:Td
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemAction
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: efd3730e6d6a
---

# NzTableFixedRow

[← all components](../../README.md) · 71.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzTableFixedRow
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTableFixedRow"]{1.000, 1.000, 0.000, 0.400, 0.875, 0.938, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
td
└─ div      when enableAutoMeasure$ / async allows
ng-content  slot: default  ·  conditionally
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTableFixedRow
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTableFixedRow: [0.93, 0.50] radius: 8, color: #1a7f37
    Td · naive-ui: [0.82, 0.48]
    NzOverflowContainer: [0.61, 0.37]
    TableCell +1 tied: [0.59, 0.10]
    NzListItemAction: [0.39, 0.51]
    ScrollAreaScrollbarShared: [0.32, 0.21]
    Marquee: [0.21, 0.29]
    WaMarkdown: [0.12, 0.62]
    NzListItemExtra: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Td · naive-ui](../tusen-ai-naive-ui/naive-ui-td.md) |
| 0.25 | 1 | [NzOverflowContainer](ng-zorro-antd-nzoverflowcontainer.md) |
| 0.25 | 2 | [TableCell](../huntabyte-bits-ui/docs-tablecell.md), [Td · docs](../huntabyte-bits-ui/docs-td.md) |
| 0.26 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.27 | 1 | [ScrollAreaScrollbarShared](../huntabyte-bits-ui/bits-ui-scrollareascrollbarshared.md) |
| 0.27 | 1 | [Marquee](../tusen-ai-naive-ui/naive-ui-marquee.md) |
| 0.28 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.28 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.28 | 2 | [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpacklayout.md), [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpacklayout.md) |
| 0.28 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.29 | 1 | [NzCardTab](ng-zorro-antd-nzcardtab.md) |
| 0.29 | 1 | [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) |
| 0.29 | 1 | [CdkTextColumn](../angular-components/angular-cdk-cdktextcolumn.md) |
| 0.29 | 1 | [NzListItemMetaDescription](ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.30 | 1 | [TableBodyCellRenderer](../leboncoin-spark-web/spark-ui-components-tablebodycellrenderer.md) |
| 0.30 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.30 | 3 | [CalendarDay](../huntabyte-bits-ui/bits-ui-calendarday.md), [CalendarHeading](../huntabyte-bits-ui/bits-ui-calendarheading.md), [RangeCalendarDay](../huntabyte-bits-ui/bits-ui-rangecalendarday.md) |
| 0.30 | 15 | [CommandGroupHeading](../huntabyte-bits-ui/bits-ui-commandgroupheading.md), [CommandViewport](../huntabyte-bits-ui/bits-ui-commandviewport.md), [DateFieldLabel](../huntabyte-bits-ui/bits-ui-datefieldlabel.md), [DatePickerCalendar](../huntabyte-bits-ui/bits-ui-datepickercalendar.md), [DateRangePickerCalendar](../huntabyte-bits-ui/bits-ui-daterangepickercalendar.md), [DialogDescription](../huntabyte-bits-ui/bits-ui-dialogdescription.md) and 9 more |
| 0.30 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.30 | 3 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/table/table-fixed-row.component.ts`
- Read on 2026-12-02
- Fingerprint `efd3730e6d6a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
