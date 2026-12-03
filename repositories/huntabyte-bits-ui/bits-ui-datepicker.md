---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-picker/components/date-picker.svelte:DatePicker
name: DatePicker
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 61.5
dimensions:
  accessibility: null
  api-design: 0.1444
  code-quality: 0.9167
  composition: 0.625
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 0.7857
  resilience: 0.7222
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-field/components/date-field.svelte:DateField
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/time-field/components/time-field.svelte:TimeField
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/link-preview/components/link-preview.svelte:LinkPreview
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu.svelte:Menu
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tooltip/components/tooltip.svelte:Tooltip
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b42caa188da1
---

# DatePicker

[← all components](../../README.md) · 61.5 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title DatePicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DatePicker"]{1.000, 0.144, 0.286, 0.000, 0.786, 0.917, 1.000, 0.722, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 14%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 79% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 72% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 36 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, onOpenChange, onOpenChangeComplete, value, onValueChange, placeholder, onPlaceholderChange, isDateUnavailable, validate, onInvalid, minValue, maxValue, disabled, readonly, granularity, readonlySegments, hourCycle, locale, hideTimeZone, required, calendarLabel, headingLevel, disableDaysOutsideMonth, preventDeselect, pagedNavigation, weekStartsOn, weekdayFormat, isDateDisabled, fixedWeeks, numberOfMonths, closeOnDateSelect, initialFocus, errorMessageId, children, monthFormat, yearFormat. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: open, onOpenChange, onOpenChangeComplete, value, onValueChange, placeholder, onPlaceholderChange, isDateUnavailable, validate, onInvalid, minValue, maxValue, disabled, readonly, granularity, readonlySegments, hourCycle, locale, hideTimeZone, required, calendarLabel, headingLevel, disableDaysOutsideMonth, preventDeselect, pagedNavigation, weekStartsOn, weekdayFormat, isDateDisabled, fixedWeeks, numberOfMonths, closeOnDateSelect, initialFocus, errorMessageId, children, monthFormat, yearFormat. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 39% | The component delivers 158.7 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
FloatingLayer.Root
└─ slot             slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FloatingLayer.Root | `#lib/bits/utilities/floating-layer/index.js` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title DatePicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DatePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    DateField: [0.82, 0.40]
    TimeField: [0.43, 0.40]
    LinkPreview: [0.26, 0.57]
    Menu: [0.24, 0.48]
    Tooltip: [0.16, 0.26]
    ContextMenu: [0.11, 0.42]
    TooltipProvider: [0.08, 0.62]
    Combobox: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [DateField](bits-ui-datefield.md) |
| 0.13 | 1 | [TimeField](bits-ui-timefield.md) |
| 0.17 | 1 | [LinkPreview](bits-ui-linkpreview.md) |
| 0.17 | 1 | [Menu](bits-ui-menu.md) |
| 0.19 | 1 | [Tooltip](bits-ui-tooltip.md) |
| 0.21 | 1 | [ContextMenu](bits-ui-contextmenu.md) |
| 0.21 | 1 | [TooltipProvider](bits-ui-tooltipprovider.md) |
| 0.21 | 1 | [Combobox](bits-ui-combobox.md) |
| 0.21 | 1 | [Select](bits-ui-select.md) |
| 0.22 | 1 | [FloatingLayerContent](bits-ui-floatinglayercontent.md) |
| 0.22 | 1 | [DateRangePicker](bits-ui-daterangepicker.md) |
| 0.22 | 2 | [MenuSub](bits-ui-menusub.md), [Popover](bits-ui-popover.md) |
| 0.22 | 2 | [AlertDialog](bits-ui-alertdialog.md), [Dialog](bits-ui-dialog.md) |
| 0.24 | 3 | [Calendar](bits-ui-calendar.md), [DateRangeField](bits-ui-daterangefield.md), [RangeCalendar](bits-ui-rangecalendar.md) |
| 0.25 | 1 | [DismissibleLayer](bits-ui-dismissiblelayer.md) |
| 0.25 | 1 | [PopperLayerForceMount](bits-ui-popperlayerforcemount.md) |
| 0.26 | 1 | [TextSelectionLayer](bits-ui-textselectionlayer.md) |
| 0.26 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.26 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.26 | 1 | [AlertDialogContent](bits-ui-alertdialogcontent.md) |
| 0.27 | 1 | [DialogContent](bits-ui-dialogcontent.md) |
| 0.27 | 1 | [TimeRangeField](bits-ui-timerangefield.md) |
| 0.27 | 1 | [MenuCheckboxItem](bits-ui-menucheckboxitem.md) |
| 0.27 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.27 | 1 | [PopperLayerInner](bits-ui-popperlayerinner.md) |
| 0.27 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.27 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.27 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.27 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.28 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.28 | 1 | [PopperLayer](bits-ui-popperlayer.md) |
| 0.28 | 1 | [Slider](bits-ui-slider.md) |
| 0.28 | 1 | [EscapeLayer](bits-ui-escapelayer.md) |
| 0.28 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.28 | 1 | [Portal](bits-ui-portal.md) |
| 0.28 | 1 | [NavigationMenu](bits-ui-navigationmenu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/date-picker/components/date-picker.svelte`
- Read on 2026-12-02
- Fingerprint `b42caa188da1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
