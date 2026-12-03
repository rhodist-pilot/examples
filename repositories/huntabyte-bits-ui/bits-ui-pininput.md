---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/pin-input/components/pin-input.svelte:PinInput
name: PinInput
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 66.76
dimensions:
  accessibility: 1
  api-design: 0.358
  code-quality: 0.9167
  composition: 0.8
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7857
  resilience: 0.7059
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - form-integration
  - import-hygiene
  - input-documentation
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-item.svelte:CommandItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-checkbox-item.svelte:MenuCheckboxItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-range-picker/components/date-range-picker.svelte:DateRangePicker
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/rating-group/components/rating-group.svelte:RatingGroup
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/pagination/components/pagination.svelte:Pagination
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: a8ceaf7d7975
---

# PinInput

[← all components](../../README.md) · 66.8 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title PinInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PinInput"]{1.000, 1.000, 0.358, 0.071, 0.000, 0.786, 0.917, 1.000, 0.706, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 79% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 71% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, inputId, ref, inputRef, maxlength, textalign, pattern, inputmode, onComplete, pushPasswordManagerStrategy, class, children, autocomplete, disabled, value, onValueChange, pasteTransformer. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, inputId, ref, inputRef, maxlength, textalign, pattern, inputmode, onComplete, pushPasswordManagerStrategy, class, children, autocomplete, disabled, value, onValueChange, pasteTransformer. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 54% | The component delivers 83.9 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ slot      slot: default
└─ div
   └─ input
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title PinInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PinInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandItem: [0.82, 0.21]
    MenuCheckboxItem: [0.38, 0.23]
    DateRangePicker: [0.28, 0.26]
    RatingGroup: [0.26, 0.11]
    Pagination: [0.24, 0.17]
    ToggleGroup: [0.17, 0.10]
    RadioGroup: [0.16, 0.23]
    Tabs: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [CommandItem](bits-ui-commanditem.md) |
| 0.26 | 1 | [MenuCheckboxItem](bits-ui-menucheckboxitem.md) |
| 0.26 | 1 | [DateRangePicker](bits-ui-daterangepicker.md) |
| 0.26 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.26 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.26 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.26 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.26 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.27 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.27 | 1 | [CommandLinkItem](bits-ui-commandlinkitem.md) |
| 0.28 | 1 | [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.28 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.28 | 3 | [Calendar](bits-ui-calendar.md), [DateRangeField](bits-ui-daterangefield.md), [RangeCalendar](bits-ui-rangecalendar.md) |
| 0.28 | 1 | [Command](bits-ui-command.md) |
| 0.28 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.29 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.29 | 1 | [Checkbox](bits-ui-checkbox.md) |
| 0.29 | 1 | [NavigationMenuSub](bits-ui-navigationmenusub.md) |
| 0.29 | 1 | [AspectRatio](bits-ui-aspectratio.md) |
| 0.29 | 1 | [Avatar](bits-ui-avatar.md) |
| 0.29 | 1 | [Switch](bits-ui-switch.md) |
| 0.29 | 1 | [CommandInput](bits-ui-commandinput.md) |
| 0.29 | 1 | [MenuSubTrigger](bits-ui-menusubtrigger.md) |
| 0.30 | 2 | [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md), [MenuRadioGroup](bits-ui-menuradiogroup.md) |
| 0.30 | 1 | [Slider](bits-ui-slider.md) |
| 0.30 | 1 | [PopperLayerInner](bits-ui-popperlayerinner.md) |
| 0.30 | 1 | [PopoverTrigger](bits-ui-popovertrigger.md) |
| 0.30 | 1 | [Toggle](bits-ui-toggle.md) |
| 0.30 | 1 | [PopperLayer](bits-ui-popperlayer.md) |
| 0.30 | 1 | [CommandGroupItems](bits-ui-commandgroupitems.md) |
| 0.30 | 1 | [SelectItem](bits-ui-selectitem.md) |
| 0.31 | 1 | [NavigationMenu](bits-ui-navigationmenu.md) |
| 0.31 | 1 | [TimeRangeField](bits-ui-timerangefield.md) |
| 0.31 | 1 | [AlertDialogContent](bits-ui-alertdialogcontent.md) |
| 0.31 | 1 | [HomeSwitch](docs-homeswitch.md) |
| 0.31 | 1 | [MenuRadioItem](bits-ui-menuradioitem.md) |
| 0.31 | 1 | [DialogContent](bits-ui-dialogcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/pin-input/components/pin-input.svelte`
- Read on 2026-12-02
- Fingerprint `a8ceaf7d7975`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
