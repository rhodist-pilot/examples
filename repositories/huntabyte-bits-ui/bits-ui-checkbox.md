---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/checkbox/components/checkbox.svelte:Checkbox
name: Checkbox
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 67.16
dimensions:
  accessibility: 1
  api-design: 0.3714
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7099
  resilience: 0.6
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/switch/components/switch.svelte:Switch
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toggle/components/toggle.svelte:Toggle
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tabs/components/tabs-trigger.svelte:TabsTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toggle-group/components/toggle-group-item.svelte:ToggleGroupItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toolbar/components/toolbar-group-item.svelte:ToolbarGroupItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3f75046a39b9
---

# Checkbox

[← all components](../../README.md) · 67.2 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Checkbox"]{1.000, 1.000, 0.371, 0.071, 0.000, 0.710, 0.938, 1.000, 0.600, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 6 | 37%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: checked, ref, onCheckedChange, children, disabled, required, name, form, value, id, indeterminate, onIndeterminateChange, child, type, readonly. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: checked, ref, onCheckedChange, children, disabled, required, name, form, value, id, indeterminate, onIndeterminateChange, child, type, readonly. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 56% | The component delivers little code from outside its own repository. | The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 1 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
slot           slot: child  ·  when child is true
button         when child is false
└─ slot        slot: default
CheckboxInput
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [CheckboxInput](bits-ui-checkboxinput.md) | `./checkbox-input.svelte` | 63.2 |

## How it compares

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch: [0.82, 0.62]
    Toggle: [0.50, 0.65]
    TabsTrigger +2 tied: [0.11, 0.52]
    PaginationPage: [0.11, 0.52]
    RatingGroup: [0.10, 0.10]
    RadioGroup: [0.10, 0.21]
    MenuCheckboxItem: [0.09, 0.28]
    PopoverTrigger: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [Switch](bits-ui-switch.md) |
| 0.11 | 1 | [Toggle](bits-ui-toggle.md) |
| 0.18 | 3 | [TabsTrigger](bits-ui-tabstrigger.md), [ToggleGroupItem](bits-ui-togglegroupitem.md), [ToolbarGroupItem](bits-ui-toolbargroupitem.md) |
| 0.19 | 1 | [PaginationPage](bits-ui-paginationpage.md) |
| 0.19 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.19 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.19 | 1 | [MenuCheckboxItem](bits-ui-menucheckboxitem.md) |
| 0.19 | 1 | [PopoverTrigger](bits-ui-popovertrigger.md) |
| 0.19 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.19 | 1 | [Command](bits-ui-command.md) |
| 0.19 | 4 | [AccordionTrigger](bits-ui-accordiontrigger.md), [PaginationNextButton](bits-ui-paginationnextbutton.md), [PaginationPrevButton](bits-ui-paginationprevbutton.md), [ToolbarButton](bits-ui-toolbarbutton.md) |
| 0.20 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.20 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.20 | 1 | [RadioGroupItem](bits-ui-radiogroupitem.md) |
| 0.20 | 1 | [TooltipTrigger](bits-ui-tooltiptrigger.md) |
| 0.20 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.20 | 1 | [Slider](bits-ui-slider.md) |
| 0.21 | 1 | [NavigationMenu](bits-ui-navigationmenu.md) |
| 0.21 | 7 | [AlertDialogCancel](bits-ui-alertdialogcancel.md), [CalendarNextButton](bits-ui-calendarnextbutton.md), [CalendarPrevButton](bits-ui-calendarprevbutton.md), [CollapsibleTrigger](bits-ui-collapsibletrigger.md), [ComboboxTrigger](bits-ui-comboboxtrigger.md), [DialogClose](bits-ui-dialogclose.md) and 1 more |
| 0.21 | 1 | [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.21 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.22 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.22 | 3 | [Calendar](bits-ui-calendar.md), [DateRangeField](bits-ui-daterangefield.md), [RangeCalendar](bits-ui-rangecalendar.md) |
| 0.22 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.23 | 1 | [NavigationMenuSub](bits-ui-navigationmenusub.md) |
| 0.23 | 1 | [MenuTrigger](bits-ui-menutrigger.md) |
| 0.23 | 1 | [AlertDialogAction](bits-ui-alertdialogaction.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/checkbox/components/checkbox.svelte`
- Read on 2026-12-02
- Fingerprint `3f75046a39b9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
