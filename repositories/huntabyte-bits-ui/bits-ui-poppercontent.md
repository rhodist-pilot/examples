---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-content.svelte:PopperContent
name: PopperContent
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 58.51
dimensions:
  accessibility: null
  api-design: 0.2667
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.6537
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - light-dependencies
  - null-tolerance
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-visible.svelte:ScrollAreaScrollbarVisible
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menubar/components/menubar-menu.svelte:MenubarMenu
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-auto.svelte:ScrollAreaScrollbarAuto
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-hover.svelte:ScrollAreaScrollbarHover
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-scroll.svelte:ScrollAreaScrollbarScroll
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8fe6078a58cd
---

# PopperContent

[← all components](../../README.md) · 58.5 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title PopperContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["PopperContent"]{1.000, 0.267, 0.071, 0.000, 0.654, 1.000, 1.000, 0.333, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 27%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 65% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, isStatic, onPlaced. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: content, isStatic, onPlaced. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Dependency weight | Performance | 39% | The component delivers little code from outside its own repository. | The component delivers 156.7 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FloatingLayerContentStatic  when isStatic is true
FloatingLayerContent        when isStatic is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FloatingLayerContent](bits-ui-floatinglayercontent.md) | `../floating-layer/components/floating-layer-content.svelte` | 60.7 |
| [FloatingLayerContentStatic](bits-ui-floatinglayercontentstatic.md) | `../floating-layer/components/floating-layer-content-static.svelte` | 67.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PopperLayerInner](bits-ui-popperlayerinner.md) | 56.3 |

## How it compares

```mermaid
quadrantChart
    title PopperContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopperContent: [0.93, 0.50] radius: 8, color: #1a7f37
    ScrollAreaScrollbarVisible: [0.82, 0.63]
    MenubarMenu: [0.30, 0.53]
    ScrollAreaScrollbarAuto +2 tied: [0.26, 0.63]
    HOC: [0.24, 0.45]
    CheckboxInput +5 tied: [0.21, 0.61]
    ScrollAreaScrollbarX +1 tied: [0.19, 0.63]
    RangeCalendarSpreadPropsTest: [0.12, 0.90]
    ScrollAreaScrollbar: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [ScrollAreaScrollbarVisible](bits-ui-scrollareascrollbarvisible.md) |
| 0.10 | 1 | [MenubarMenu](bits-ui-menubarmenu.md) |
| 0.11 | 3 | [ScrollAreaScrollbarAuto](bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](bits-ui-scrollareascrollbarscroll.md) |
| 0.11 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.11 | 6 | [CheckboxInput](bits-ui-checkboxinput.md), [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md), [RadioGroupInput](bits-ui-radiogroupinput.md), [RatingGroupInput](bits-ui-ratinggroupinput.md), [SwitchInput](bits-ui-switchinput.md), [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) |
| 0.12 | 2 | [ScrollAreaScrollbarX](bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](bits-ui-scrollareascrollbary.md) |
| 0.12 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.13 | 1 | [ScrollAreaScrollbar](bits-ui-scrollareascrollbar.md) |
| 0.13 | 1 | [PopoverContent](docs-popovercontent.md) |
| 0.13 | 2 | [PropsBindableBadge](docs-propsbindablebadge.md), [PropsRequiredBadge](docs-propsrequiredbadge.md) |
| 0.15 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.15 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.16 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.16 | 3 | [AccordionDemoMultiple](docs-accordiondemomultiple.md), [AccordionDemoSingle](docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.16 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.16 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.16 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.16 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.16 | 2 | [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md), [TooltipContentStatic](bits-ui-tooltipcontentstatic.md) |
| 0.16 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.16 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.16 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.16 | 1 | [RatingGroupDemoCustom](docs-ratinggroupdemocustom.md) |
| 0.17 | 1 | [MenuArrow](bits-ui-menuarrow.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-content.svelte`
- Read on 2026-12-02
- Fingerprint `8fe6078a58cd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
