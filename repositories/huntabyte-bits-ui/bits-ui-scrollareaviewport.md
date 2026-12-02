---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-viewport.svelte:ScrollAreaViewport
name: ScrollAreaViewport
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 61.31
dimensions:
  accessibility: null
  api-design: 0.3889
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8571
  resilience: 0.3333
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-group-items.svelte:CommandGroupItems
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/aspect-ratio/components/aspect-ratio.svelte:AspectRatio
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/select/components/select-viewport.svelte:SelectViewport
  - huntabyte/bits-ui#docs/src/lib/components/steps.svelte:Steps
  - huntabyte/bits-ui#docs/src/lib/components/ui/alert/alert-description.svelte:AlertDescription
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 850ab4fb2935
---

# ScrollAreaViewport

[← all components](../../README.md) · 61.3 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ScrollAreaViewport
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ScrollAreaViewport"]{1.000, 0.389, 0.071, 0.000, 0.857, 0.917, 1.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 39%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 | 86% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, id, children. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: ref, id, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 56% | The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ div
   └─ slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ScrollAreaViewport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollAreaViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandGroupItems: [0.82, 0.47]
    AspectRatio · bits-ui: [0.77, 0.50]
    SelectViewport: [0.36, 0.48]
    Steps: [0.36, 0.33]
    AlertDescription: [0.22, 0.33]
    CommandItem: [0.13, 0.57]
    ContextMenuTrigger: [0.10, 0.50]
    NzListItemMetaDescription: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [CommandGroupItems](bits-ui-commandgroupitems.md) |
| 0.16 | 1 | [AspectRatio · bits-ui](bits-ui-aspectratio.md) |
| 0.19 | 1 | [SelectViewport](bits-ui-selectviewport.md) |
| 0.19 | 1 | [Steps](docs-steps.md) |
| 0.20 | 1 | [AlertDescription](docs-alertdescription.md) |
| 0.20 | 1 | [CommandItem](bits-ui-commanditem.md) |
| 0.20 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.20 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.21 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.21 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.21 | 1 | [HomeSwitch](docs-homeswitch.md) |
| 0.22 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.22 | 1 | [MenuSubTrigger](bits-ui-menusubtrigger.md) |
| 0.22 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.22 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.22 | 1 | [CircularMeter.Content](../leboncoin-spark-web/spark-ui-components-circularmeter-content.md) |
| 0.22 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.22 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.22 | 1 | [AspectRatio · @radix-ui/react-aspect-ratio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.23 | 15 | [CommandGroupHeading](bits-ui-commandgroupheading.md), [CommandViewport](bits-ui-commandviewport.md), [DateFieldLabel](bits-ui-datefieldlabel.md), [DatePickerCalendar](bits-ui-datepickercalendar.md), [DateRangePickerCalendar](bits-ui-daterangepickercalendar.md), [DialogDescription](bits-ui-dialogdescription.md) and 9 more |
| 0.23 | 1 | [SegmentedGauge.Track](../leboncoin-spark-web/spark-ui-components-segmentedgauge-track.md) |
| 0.23 | 1 | [Carousel.Controls](../leboncoin-spark-web/spark-ui-components-carousel-controls.md) |
| 0.23 | 1 | [CommandList](bits-ui-commandlist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-viewport.svelte`
- Read on 2026-12-02
- Fingerprint `850ab4fb2935`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
