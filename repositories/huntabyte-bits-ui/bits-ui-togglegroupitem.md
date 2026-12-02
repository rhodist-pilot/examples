---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toggle-group/components/toggle-group-item.svelte:ToggleGroupItem
name: ToggleGroupItem
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 66.84
dimensions:
  accessibility: 1
  api-design: 0.4048
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7857
  resilience: 0.4286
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
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tabs/components/tabs-trigger.svelte:TabsTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toolbar/components/toolbar-group-item.svelte:ToolbarGroupItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/accordion/components/accordion-trigger.svelte:AccordionTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/pagination/components/pagination-next-button.svelte:PaginationNextButton
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/pagination/components/pagination-prev-button.svelte:PaginationPrevButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 3b9c362153f3
---

# ToggleGroupItem

[← all components](../../README.md) · 66.8 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ToggleGroupItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ToggleGroupItem"]{1.000, 1.000, 0.405, 0.071, 0.000, 0.786, 0.917, 1.000, 0.429, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 40%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 79% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 43%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, ref, value, disabled, id, type. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, child, ref, value, disabled, id, type. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 43% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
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

3 elements, nested 2 deep: 1 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
slot     slot: child  ·  when child is true
button   when child is false
└─ slot  slot: default
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [TabsTrigger](bits-ui-tabstrigger.md) | identical |
| [ToolbarGroupItem](bits-ui-toolbargroupitem.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ToggleGroupItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToggleGroupItem +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    AccordionTrigger +3 tied: [0.82, 0.62]
    PaginationPage: [0.82, 0.50]
    RadioGroupItem: [0.78, 0.34]
    AlertDialogCancel +6 tied: [0.68, 0.45]
    AlertDialogAction +1 tied: [0.52, 0.20]
    MenuTrigger: [0.17, 0.62]
    MenubarTrigger +1 tied: [0.14, 0.45]
    PopoverTrigger: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [TabsTrigger](bits-ui-tabstrigger.md), [ToolbarGroupItem](bits-ui-toolbargroupitem.md) |
| 0.02 | 4 | [AccordionTrigger](bits-ui-accordiontrigger.md), [PaginationNextButton](bits-ui-paginationnextbutton.md), [PaginationPrevButton](bits-ui-paginationprevbutton.md), [ToolbarButton](bits-ui-toolbarbutton.md) |
| 0.02 | 1 | [PaginationPage](bits-ui-paginationpage.md) |
| 0.02 | 1 | [RadioGroupItem](bits-ui-radiogroupitem.md) |
| 0.04 | 7 | [AlertDialogCancel](bits-ui-alertdialogcancel.md), [CalendarNextButton](bits-ui-calendarnextbutton.md), [CalendarPrevButton](bits-ui-calendarprevbutton.md), [CollapsibleTrigger](bits-ui-collapsibletrigger.md), [ComboboxTrigger](bits-ui-comboboxtrigger.md), [DialogClose](bits-ui-dialogclose.md) and 1 more |
| 0.06 | 2 | [AlertDialogAction](bits-ui-alertdialogaction.md), [PopoverClose](bits-ui-popoverclose.md) |
| 0.11 | 1 | [MenuTrigger](bits-ui-menutrigger.md) |
| 0.11 | 2 | [MenubarTrigger](bits-ui-menubartrigger.md), [SelectTrigger](bits-ui-selecttrigger.md) |
| 0.12 | 1 | [PopoverTrigger](bits-ui-popovertrigger.md) |
| 0.13 | 1 | [Toggle](bits-ui-toggle.md) |
| 0.13 | 1 | [TooltipTrigger](bits-ui-tooltiptrigger.md) |
| 0.15 | 1 | [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) |
| 0.16 | 1 | [Switch](bits-ui-switch.md) |
| 0.18 | 1 | [ToolbarLink](bits-ui-toolbarlink.md) |
| 0.18 | 1 | [Checkbox](bits-ui-checkbox.md) |
| 0.19 | 1 | [ScrollArea](bits-ui-scrollarea.md) |
| 0.19 | 3 | [MenuItem](bits-ui-menuitem.md), [Meter](bits-ui-meter.md), [Progress](bits-ui-progress.md) |
| 0.20 | 5 | [AccordionContent](bits-ui-accordioncontent.md), [CollapsibleContent](bits-ui-collapsiblecontent.md), [CommandGroup](bits-ui-commandgroup.md), [Separator](bits-ui-separator.md), [Toolbar](bits-ui-toolbar.md) |
| 0.20 | 4 | [AccordionItem](bits-ui-accordionitem.md), [MenuRadioItem](bits-ui-menuradioitem.md), [RatingGroupItem](bits-ui-ratinggroupitem.md), [TabsContent](bits-ui-tabscontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/toggle-group/components/toggle-group-item.svelte`
- Read on 2026-12-02
- Fingerprint `3b9c362153f3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
