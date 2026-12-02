---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-group-items.svelte:CommandGroupItems
name: CommandGroupItems
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 59.96
dimensions:
  accessibility: null
  api-design: 0.375
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7099
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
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
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/aspect-ratio/components/aspect-ratio.svelte:AspectRatio
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-item.svelte:CommandItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/context-menu/components/context-menu-trigger.svelte:ContextMenuTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-sub-trigger.svelte:MenuSubTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-viewport.svelte:ScrollAreaViewport
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4b7b2dd58729
---

# CommandGroupItems

[← all components](../../README.md) · 60.0 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CommandGroupItems
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CommandGroupItems"]{1.000, 0.375, 0.071, 0.000, 0.710, 0.938, 1.000, 0.250, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 38%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 25%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, children, child. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, ref, children, child. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 25% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 56% | The component delivers little code from outside its own repository. | The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ slot     slot: child  ·  when child is true
└─ div      when child is false
   └─ slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CommandGroupItems
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CommandGroupItems: [0.93, 0.50] radius: 8, color: #1a7f37
    AspectRatio: [0.82, 0.72]
    CommandItem: [0.34, 0.81]
    ContextMenuTrigger: [0.27, 0.58]
    MenuSubTrigger: [0.19, 0.74]
    ScrollAreaViewport: [0.13, 0.66]
    Steps: [0.12, 0.10]
    CommandGroupHeading +14 tied: [0.08, 0.56]
    CommandList +2 tied: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [AspectRatio](bits-ui-aspectratio.md) |
| 0.11 | 1 | [CommandItem](bits-ui-commanditem.md) |
| 0.13 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.14 | 1 | [MenuSubTrigger](bits-ui-menusubtrigger.md) |
| 0.16 | 1 | [ScrollAreaViewport](bits-ui-scrollareaviewport.md) |
| 0.16 | 1 | [Steps](docs-steps.md) |
| 0.16 | 15 | [CommandGroupHeading](bits-ui-commandgroupheading.md), [CommandViewport](bits-ui-commandviewport.md), [DateFieldLabel](bits-ui-datefieldlabel.md), [DatePickerCalendar](bits-ui-datepickercalendar.md), [DateRangePickerCalendar](bits-ui-daterangepickercalendar.md), [DialogDescription](bits-ui-dialogdescription.md) and 9 more |
| 0.17 | 3 | [CommandList](bits-ui-commandlist.md), [PinInputCell](bits-ui-pininputcell.md), [ScrollAreaThumbImpl](bits-ui-scrollareathumbimpl.md) |
| 0.17 | 3 | [CalendarDay](bits-ui-calendarday.md), [CalendarHeading](bits-ui-calendarheading.md), [RangeCalendarDay](bits-ui-rangecalendarday.md) |
| 0.17 | 3 | [AccordionHeader](bits-ui-accordionheader.md), [CommandLoading](bits-ui-commandloading.md), [DialogTitle](bits-ui-dialogtitle.md) |
| 0.17 | 1 | [AlertDescription](docs-alertdescription.md) |
| 0.17 | 4 | [CommandEmpty](bits-ui-commandempty.md), [CommandSeparator](bits-ui-commandseparator.md), [DialogOverlay](bits-ui-dialogoverlay.md), [PopoverOverlay](bits-ui-popoveroverlay.md) |
| 0.17 | 2 | [RatingGroupItem](bits-ui-ratinggroupitem.md), [TabsContent](bits-ui-tabscontent.md) |
| 0.17 | 1 | [CommandLinkItem](bits-ui-commandlinkitem.md) |
| 0.17 | 2 | [AccordionContent](bits-ui-accordioncontent.md), [CollapsibleContent](bits-ui-collapsiblecontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/command/components/command-group-items.svelte`
- Read on 2026-12-02
- Fingerprint `4b7b2dd58729`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
