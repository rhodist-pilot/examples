---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/calendar/components/calendar.svelte:Calendar
name: Calendar
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 60.39
dimensions:
  accessibility: null
  api-design: 0.2816
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.5283
  resilience: 0.6897
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - small-bundle
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-range-field/components/date-range-field.svelte:DateRangeField
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/range-calendar/components/range-calendar.svelte:RangeCalendar
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-range-picker/components/date-range-picker.svelte:DateRangePicker
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/rating-group/components/rating-group.svelte:RatingGroup
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/time-range-field/components/time-range-field.svelte:TimeRangeField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 45b8852bab79
---

# Calendar

[← all components](../../README.md) · 60.4 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Calendar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Calendar"]{1.000, 0.282, 0.071, 0.000, 0.528, 0.938, 1.000, 0.690, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 28%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 53%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 69% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 29 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, id, ref, value, onValueChange, placeholder, onPlaceholderChange, weekdayFormat, weekStartsOn, pagedNavigation, isDateDisabled, isDateUnavailable, fixedWeeks, numberOfMonths, locale, calendarLabel, headingLevel, disabled, readonly, minValue, maxValue, preventDeselect, type, disableDaysOutsideMonth, initialFocus, maxDays, monthFormat, yearFormat. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 52805 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: child, children, id, ref, value, onValueChange, placeholder, onPlaceholderChange, weekdayFormat, weekStartsOn, pagedNavigation, isDateDisabled, isDateUnavailable, fixedWeeks, numberOfMonths, locale, calendarLabel, headingLevel, disabled, readonly, minValue, maxValue, preventDeselect, type, disableDaysOutsideMonth, initialFocus, maxDays, monthFormat, yearFormat. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 54% | The component delivers little code from outside its own repository. | The component delivers 83.7 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 69% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
slot     slot: child  ·  when child is true
div      when child is false
└─ slot  slot: default
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [DateRangeField](bits-ui-daterangefield.md) | identical |
| [RangeCalendar](bits-ui-rangecalendar.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Calendar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Calendar +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    DateRangePicker: [0.82, 0.75]
    RatingGroup: [0.46, 0.63]
    TimeRangeField: [0.41, 0.72]
    RadioGroup: [0.35, 0.73]
    MenuCheckboxItem: [0.29, 0.79]
    Command: [0.15, 0.90]
    Pagination: [0.15, 0.75]
    ToggleGroup: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [DateRangeField](bits-ui-daterangefield.md), [RangeCalendar](bits-ui-rangecalendar.md) |
| 0.11 | 1 | [DateRangePicker](bits-ui-daterangepicker.md) |
| 0.12 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.12 | 1 | [TimeRangeField](bits-ui-timerangefield.md) |
| 0.13 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.13 | 1 | [MenuCheckboxItem](bits-ui-menucheckboxitem.md) |
| 0.13 | 1 | [Command](bits-ui-command.md) |
| 0.13 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.14 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.14 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.15 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.16 | 1 | [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.17 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.17 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.18 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.18 | 1 | [NavigationMenuSub](bits-ui-navigationmenusub.md) |
| 0.19 | 1 | [Avatar](bits-ui-avatar.md) |
| 0.20 | 2 | [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md), [MenuRadioGroup](bits-ui-menuradiogroup.md) |
| 0.20 | 1 | [Slider](bits-ui-slider.md) |
| 0.20 | 1 | [SelectItem](bits-ui-selectitem.md) |
| 0.21 | 1 | [NavigationMenu](bits-ui-navigationmenu.md) |
| 0.21 | 1 | [MenuRadioItem](bits-ui-menuradioitem.md) |
| 0.22 | 3 | [MenuItem](bits-ui-menuitem.md), [Meter](bits-ui-meter.md), [Progress](bits-ui-progress.md) |
| 0.22 | 1 | [Checkbox](bits-ui-checkbox.md) |
| 0.22 | 1 | [ScrollArea](bits-ui-scrollarea.md) |
| 0.23 | 1 | [AccordionItem](bits-ui-accordionitem.md) |
| 0.23 | 1 | [Switch](bits-ui-switch.md) |
| 0.23 | 5 | [AccordionContent](bits-ui-accordioncontent.md), [CollapsibleContent](bits-ui-collapsiblecontent.md), [CommandGroup](bits-ui-commandgroup.md), [Separator](bits-ui-separator.md), [Toolbar](bits-ui-toolbar.md) |
| 0.24 | 1 | [DatePicker](bits-ui-datepicker.md) |
| 0.24 | 2 | [RatingGroupItem](bits-ui-ratinggroupitem.md), [TabsContent](bits-ui-tabscontent.md) |
| 0.24 | 1 | [DateField](bits-ui-datefield.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/calendar/components/calendar.svelte`
- Read on 2026-12-02
- Fingerprint `45b8852bab79`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
