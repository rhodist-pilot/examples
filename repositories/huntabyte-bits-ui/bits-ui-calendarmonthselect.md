---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/calendar/components/calendar-month-select.svelte:CalendarMonthSelect
name: CalendarMonthSelect
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 60.73
dimensions:
  accessibility: 0.8889
  api-design: 0.4167
  code-quality: 0.9167
  composition: 0.8
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.7857
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - focus-management
  - form-integration
  - import-hygiene
  - input-defaults
  - input-documentation
  - pluralization
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/calendar/components/calendar-year-select.svelte:CalendarYearSelect
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/pagination/components/pagination-page.svelte:PaginationPage
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tabs/components/tabs-trigger.svelte:TabsTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toggle-group/components/toggle-group-item.svelte:ToggleGroupItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toolbar/components/toolbar-group-item.svelte:ToolbarGroupItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 503f736781dd
---

# CalendarMonthSelect

[← all components](../../README.md) · 60.7 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CalendarMonthSelect
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["CalendarMonthSelect"]{0.889, 1.000, 0.417, 0.071, 0.000, 0.786, 0.917, 1.000, 0.000, 0.250, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 89% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 42%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 79% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, ref, id, months, monthFormat, disabled, aria-label. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, child, ref, id, months, monthFormat, disabled, aria-label. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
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

4 elements, nested 2 deep: 2 interactive, 4 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
slot       slot: child  ·  when child is true
select     when child is false
├─ slot    slot: default  ·  when children is true
└─ option  text from computed  ·  when monthSelectState.monthItems is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **option** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [CalendarYearSelect](bits-ui-calendaryearselect.md) | identical |

## How it compares

```mermaid
quadrantChart
    title CalendarMonthSelect
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CalendarMonthSelect +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    PaginationPage: [0.82, 0.87]
    TabsTrigger +2 tied: [0.69, 0.87]
    AccordionTrigger +3 tied: [0.57, 0.90]
    RadioGroupItem: [0.46, 0.83]
    AlertDialogCancel +6 tied: [0.25, 0.86]
    ToolbarLink: [0.22, 0.74]
    MenuRadioItem: [0.12, 0.59]
    MenuItem +2 tied: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [CalendarYearSelect](bits-ui-calendaryearselect.md) |
| 0.25 | 1 | [PaginationPage](bits-ui-paginationpage.md) |
| 0.25 | 3 | [TabsTrigger](bits-ui-tabstrigger.md), [ToggleGroupItem](bits-ui-togglegroupitem.md), [ToolbarGroupItem](bits-ui-toolbargroupitem.md) |
| 0.25 | 4 | [AccordionTrigger](bits-ui-accordiontrigger.md), [PaginationNextButton](bits-ui-paginationnextbutton.md), [PaginationPrevButton](bits-ui-paginationprevbutton.md), [ToolbarButton](bits-ui-toolbarbutton.md) |
| 0.25 | 1 | [RadioGroupItem](bits-ui-radiogroupitem.md) |
| 0.25 | 7 | [AlertDialogCancel](bits-ui-alertdialogcancel.md), [CalendarNextButton](bits-ui-calendarnextbutton.md), [CalendarPrevButton](bits-ui-calendarprevbutton.md), [CollapsibleTrigger](bits-ui-collapsibletrigger.md), [ComboboxTrigger](bits-ui-comboboxtrigger.md), [DialogClose](bits-ui-dialogclose.md) and 1 more |
| 0.25 | 1 | [ToolbarLink](bits-ui-toolbarlink.md) |
| 0.26 | 1 | [MenuRadioItem](bits-ui-menuradioitem.md) |
| 0.26 | 3 | [MenuItem](bits-ui-menuitem.md), [Meter](bits-ui-meter.md), [Progress](bits-ui-progress.md) |
| 0.26 | 1 | [ScrollArea](bits-ui-scrollarea.md) |
| 0.26 | 1 | [SelectItem](bits-ui-selectitem.md) |
| 0.26 | 1 | [AccordionItem](bits-ui-accordionitem.md) |
| 0.26 | 5 | [AccordionContent](bits-ui-accordioncontent.md), [CollapsibleContent](bits-ui-collapsiblecontent.md), [CommandGroup](bits-ui-commandgroup.md), [Separator](bits-ui-separator.md), [Toolbar](bits-ui-toolbar.md) |
| 0.26 | 2 | [RatingGroupItem](bits-ui-ratinggroupitem.md), [TabsContent](bits-ui-tabscontent.md) |
| 0.26 | 2 | [AlertDialogAction](bits-ui-alertdialogaction.md), [PopoverClose](bits-ui-popoverclose.md) |
| 0.26 | 2 | [DateRangeFieldInput](bits-ui-daterangefieldinput.md), [TimeRangeFieldInput](bits-ui-timerangefieldinput.md) |
| 0.26 | 2 | [SelectScrollDownButton](bits-ui-selectscrolldownbutton.md), [SelectScrollUpButton](bits-ui-selectscrollupbutton.md) |
| 0.26 | 2 | [CommandEmpty](bits-ui-commandempty.md), [CommandSeparator](bits-ui-commandseparator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/calendar/components/calendar-month-select.svelte`
- Read on 2026-12-02
- Fingerprint `503f736781dd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
