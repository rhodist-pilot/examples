---
component: huntabyte/bits-ui#docs/src/lib/components/demos/range-calendar-demo-exclude-disabled.svelte:RangeCalendarDemoExcludeDisabled
name: RangeCalendarDemoExcludeDisabled
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 49.09
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7225
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 19
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - null-tolerance
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/routes/(docs)/sink/range-cal.svelte:RangeCal
  - huntabyte/bits-ui#docs/src/lib/components/demos/range-calendar-demo.svelte:RangeCalendarDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/range-calendar-demo-max.svelte:RangeCalendarDemoMax
  - huntabyte/bits-ui#docs/src/lib/components/demos/range-calendar-demo-min.svelte:RangeCalendarDemoMin
  - huntabyte/bits-ui#docs/src/lib/components/demos/range-calendar-demo-min-max.svelte:RangeCalendarDemoMinMax
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1d63dba8be95
---

# RangeCalendarDemoExcludeDisabled

[← all components](../../README.md) · 49.1 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RangeCalendarDemoExcludeDisabled
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RangeCalendarDemoExcludeDisabled"]{1.000, 0.200, 0.000, 0.000, 0.723, 0.938, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 72% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 45% | The component delivers little code from outside its own repository. | The component delivers 124.7 KB of code from outside its repository, most of it from tailwind-merge, @internationalized/date, phosphor-svelte. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RangeCalendar.Root
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RangeCalendar.Root | `bits-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 5 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [RangeCal](docs-rangecal.md) | identical |
| [RangeCalendarDemo](docs-rangecalendardemo.md) | identical |
| [RangeCalendarDemoMax](docs-rangecalendardemomax.md) | identical |
| [RangeCalendarDemoMin](docs-rangecalendardemomin.md) | identical |
| [RangeCalendarDemoMinMax](docs-rangecalendardemominmax.md) | identical |

## How it compares

```mermaid
quadrantChart
    title RangeCalendarDemoExcludeDisabled
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RangeCalendarDemoExcludeDisabled +5 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    CalendarDemo +6 tied: [0.82, 0.60]
    Projects: [0.77, 0.63]
    DateField +2 tied: [0.75, 0.63]
    TooltipTetherRegistryTest: [0.54, 0.90]
    SelectDemoTransition: [0.49, 0.61]
    HomeSelect: [0.39, 0.76]
    CommandFlatScrollTest: [0.26, 0.88]
    RatingGroupDemoCustom: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 5 | [RangeCal](docs-rangecal.md), [RangeCalendarDemo](docs-rangecalendardemo.md), [RangeCalendarDemoMax](docs-rangecalendardemomax.md), [RangeCalendarDemoMin](docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](docs-rangecalendardemominmax.md) |
| 0.12 | 7 | [CalendarDemo](docs-calendardemo.md), [CalendarDemoMax](docs-calendardemomax.md), [CalendarDemoSelects](docs-calendardemoselects.md), [PaginationDemo](docs-paginationdemo.md), [PinInputDemo](docs-pininputdemo.md), [RatingGroupDemo](docs-ratinggroupdemo.md) and 1 more |
| 0.13 | 1 | [Projects](docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.13 | 3 | [DateField](docs-datefield.md), [TooltipDemoSingleton](docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](docs-tooltipdemosingletonforcemount.md) |
| 0.14 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.14 | 1 | [SelectDemoTransition](docs-selectdemotransition.md) |
| 0.15 | 1 | [HomeSelect](docs-homeselect.md) |
| 0.16 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.17 | 1 | [RatingGroupDemoCustom](docs-ratinggroupdemocustom.md) |
| 0.17 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.17 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.17 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.17 | 3 | [AccordionDemoMultiple](docs-accordiondemomultiple.md), [AccordionDemoSingle](docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.18 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.18 | 2 | [DateFieldDemo](docs-datefielddemo.md), [TimeFieldDemo](docs-timefielddemo.md) |
| 0.18 | 2 | [AlertDialog](bits-ui-alertdialog.md), [Dialog](bits-ui-dialog.md) |
| 0.18 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.18 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.18 | 1 | [MenuSub](bits-ui-menusub.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/range-calendar-demo-exclude-disabled.svelte`
- Read on 2026-12-02
- Fingerprint `1d63dba8be95`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
