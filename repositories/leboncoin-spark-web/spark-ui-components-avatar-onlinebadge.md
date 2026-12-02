---
component: leboncoin/spark-web#packages/components/src/avatar/AvatarOnlineBadge.tsx:Avatar.OnlineBadge
name: Avatar.OnlineBadge
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 82.41
dimensions:
  accessibility: 0.8
  api-design: 0.8
  code-quality: 0.9684
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.7385
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - semantic-elements
  - small-dependency-tree
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/spinner/Spinner.tsx:Spinner
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-auto.svelte:ScrollAreaScrollbarAuto
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-hover.svelte:ScrollAreaScrollbarHover
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-scroll.svelte:ScrollAreaScrollbarScroll
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-x.svelte:ScrollAreaScrollbarX
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ff7ef9f7799d
---

# Avatar.OnlineBadge

[← all components](../../README.md) · 82.4 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Avatar.OnlineBadge
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar.OnlineBadge"]{0.800, 1.000, 0.800, 0.563, 0.740, 0.739, 0.968, 0.635, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: angle. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/components/src/avatar/AvatarOnlineBadge.tsx:36` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  role="status"  ·  aria-label="(dynamic)"
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yAvatar](spark-a11yavatar.md) | 56.9 |

## How it compares

```mermaid
quadrantChart
    title Avatar.OnlineBadge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Avatar.OnlineBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    Spinner: [0.82, 0.35]
    ScrollAreaScrollbarAuto +2 tied: [0.23, 0.25]
    ScrollAreaScrollbarX +1 tied: [0.22, 0.25]
    HOC: [0.21, 0.15]
    MenubarMenu: [0.21, 0.19]
    CheckboxInput +5 tied: [0.21, 0.24]
    RangeCalendarSpreadPropsTest: [0.15, 0.41]
    PopoverContent: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [Spinner](spark-ui-components-spinner.md) |
| 0.21 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.21 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.21 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.21 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.21 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.21 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.22 | 1 | [PopoverContent](../huntabyte-bits-ui/docs-popovercontent.md) |
| 0.22 | 2 | [PropsBindableBadge](../huntabyte-bits-ui/docs-propsbindablebadge.md), [PropsRequiredBadge](../huntabyte-bits-ui/docs-propsrequiredbadge.md) |
| 0.23 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.23 | 1 | [ScrollAreaScrollbarVisible](../huntabyte-bits-ui/bits-ui-scrollareascrollbarvisible.md) |
| 0.23 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.23 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.23 | 1 | [PopperContent](../huntabyte-bits-ui/bits-ui-poppercontent.md) |
| 0.23 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.23 | 3 | [AccordionDemoMultiple](../huntabyte-bits-ui/docs-accordiondemomultiple.md), [AccordionDemoSingle](../huntabyte-bits-ui/docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.24 | 1 | [ButtonDemo](../huntabyte-bits-ui/docs-buttondemo.md) |
| 0.24 | 1 | [SparkUIProgressBar](../leboncoin-spark-ios/spark-sparkuiprogressbar.md) |
| 0.24 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.24 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.24 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.24 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.24 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.24 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.24 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.24 | 1 | [MenuArrow](../huntabyte-bits-ui/bits-ui-menuarrow.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/avatar/AvatarOnlineBadge.tsx`
- Read on 2026-12-02
- Fingerprint `ff7ef9f7799d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
