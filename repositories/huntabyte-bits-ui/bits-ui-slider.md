---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/slider/components/slider.svelte:Slider
name: Slider
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 60.09
dimensions:
  accessibility: null
  api-design: 0.2951
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.672
  resilience: 0.4706
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 16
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
  - null-tolerance
  - small-bundle
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/rating-group/components/rating-group.svelte:RatingGroup
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/radio-group/components/radio-group.svelte:RadioGroup
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-checkbox-item.svelte:MenuCheckboxItem
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command.svelte:Command
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/pagination/components/pagination.svelte:Pagination
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 397f21062b18
---

# Slider

[← all components](../../README.md) · 60.1 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Slider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Slider"]{1.000, 0.295, 0.071, 0.000, 0.672, 0.938, 1.000, 0.471, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 30%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 67% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 47%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref, value, type, onValueChange, onValueCommit, disabled, min, max, step, dir, autoSort, orientation, thumbPositioning, trackPadding. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, child, id, ref, value, type, onValueChange, onValueCommit, disabled, min, max, step, dir, autoSort, orientation, thumbPositioning, trackPadding. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Bundle size | Performance | 27% | The component's built code stays within the organization's budget for its category. | Raw bundle is 37720 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 47% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 47% | Every optional input can be left out without breaking the component. | Add defensive access for the 9 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 55% | The component delivers little code from outside its own repository. | The component delivers 83.4 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
slot     slot: child  ·  when child is true
span     when child is false
└─ slot  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Slider: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingGroup: [0.82, 0.64]
    RadioGroup: [0.70, 0.73]
    MenuCheckboxItem: [0.63, 0.79]
    Command: [0.46, 0.90]
    Pagination: [0.46, 0.75]
    ToggleGroup: [0.39, 0.70]
    Tabs: [0.27, 0.80]
    Accordion: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.16 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.17 | 1 | [MenuCheckboxItem](bits-ui-menucheckboxitem.md) |
| 0.17 | 1 | [Command](bits-ui-command.md) |
| 0.17 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.17 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.18 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.18 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.19 | 1 | [NavigationMenu](bits-ui-navigationmenu.md) |
| 0.19 | 1 | [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.20 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.20 | 3 | [Calendar](bits-ui-calendar.md), [DateRangeField](bits-ui-daterangefield.md), [RangeCalendar](bits-ui-rangecalendar.md) |
| 0.20 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.20 | 1 | [Checkbox](bits-ui-checkbox.md) |
| 0.20 | 1 | [SliderThumb](bits-ui-sliderthumb.md) |
| 0.21 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.21 | 1 | [NavigationMenuSub](bits-ui-navigationmenusub.md) |
| 0.21 | 1 | [Switch](bits-ui-switch.md) |
| 0.21 | 2 | [SliderThumbLabel](bits-ui-sliderthumblabel.md), [SliderTickLabel](bits-ui-sliderticklabel.md) |
| 0.21 | 1 | [Avatar](bits-ui-avatar.md) |
| 0.22 | 2 | [MenuCheckboxGroup](bits-ui-menucheckboxgroup.md), [MenuRadioGroup](bits-ui-menuradiogroup.md) |
| 0.22 | 4 | [DateFieldSegment](bits-ui-datefieldsegment.md), [Label](bits-ui-label.md), [SliderTick](bits-ui-slidertick.md), [TimeFieldSegment](bits-ui-timefieldsegment.md) |
| 0.22 | 1 | [SelectItem](bits-ui-selectitem.md) |
| 0.22 | 1 | [DateRangePicker](bits-ui-daterangepicker.md) |
| 0.23 | 1 | [TimeRangeField](bits-ui-timerangefield.md) |
| 0.23 | 1 | [MenuRadioItem](bits-ui-menuradioitem.md) |
| 0.23 | 6 | [AvatarFallback](bits-ui-avatarfallback.md), [CheckboxGroupLabel](bits-ui-checkboxgrouplabel.md), [DateRangeFieldLabel](bits-ui-daterangefieldlabel.md), [SliderRange](bits-ui-sliderrange.md), [SwitchThumb](bits-ui-switchthumb.md), [TimeRangeFieldLabel](bits-ui-timerangefieldlabel.md) |
| 0.24 | 1 | [Toggle](bits-ui-toggle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/slider/components/slider.svelte`
- Read on 2026-12-02
- Fingerprint `397f21062b18`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
