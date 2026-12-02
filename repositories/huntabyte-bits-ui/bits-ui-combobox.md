---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/combobox/components/combobox.svelte:Combobox
name: Combobox
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 55.58
dimensions:
  accessibility: null
  api-design: 0.26
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.7326
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - pluralization
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/select/components/select.svelte:Select
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/link-preview/components/link-preview.svelte:LinkPreview
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu.svelte:Menu
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-picker/components/date-picker.svelte:DatePicker
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-field/components/date-field.svelte:DateField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 12f1c03fdf87
---

# Combobox

[← all components](../../README.md) · 55.6 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Combobox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Combobox"]{1.000, 0.260, 0.071, 0.000, 0.733, 0.938, 1.000, 0.000, 0.400, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 26%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 2 could not be checked | 73% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 40%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onValueChange, name, disabled, type, open, onOpenChange, onOpenChangeComplete, loop, scrollAlignment, required, items, allowDeselect, inputValue, children. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: value, onValueChange, name, disabled, type, open, onOpenChange, onOpenChangeComplete, loop, scrollAlignment, required, items, allowDeselect, inputValue, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
FloatingLayer
└─ slot             slot: default
ListboxHiddenInput  when Array.isArray(…) is true
ListboxHiddenInput  when Array.isArray(…) is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FloatingLayer](bits-ui-floatinglayer.md) | `#lib/bits/utilities/floating-layer/components/floating-layer.svelte` | 70.3 |
| ListboxHiddenInput | `#lib/bits/select/components/select-hidden-input.svelte` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Combobox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Combobox: [0.93, 0.50] radius: 8, color: #1a7f37
    Select: [0.82, 0.48]
    LinkPreview: [0.20, 0.80]
    Menu: [0.19, 0.77]
    DatePicker: [0.17, 0.76]
    DateField: [0.17, 0.66]
    Tooltip: [0.13, 0.62]
    ContextMenu: [0.10, 0.72]
    TooltipProvider: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 1 | [Select](bits-ui-select.md) |
| 0.20 | 1 | [LinkPreview](bits-ui-linkpreview.md) |
| 0.21 | 1 | [Menu](bits-ui-menu.md) |
| 0.21 | 1 | [DatePicker](bits-ui-datepicker.md) |
| 0.21 | 1 | [DateField](bits-ui-datefield.md) |
| 0.23 | 1 | [Tooltip](bits-ui-tooltip.md) |
| 0.23 | 1 | [ContextMenu](bits-ui-contextmenu.md) |
| 0.24 | 1 | [TooltipProvider](bits-ui-tooltipprovider.md) |
| 0.24 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.24 | 2 | [MenuSub](bits-ui-menusub.md), [Popover](bits-ui-popover.md) |
| 0.25 | 1 | [RatingGroup](bits-ui-ratinggroup.md) |
| 0.25 | 1 | [RadioGroup](bits-ui-radiogroup.md) |
| 0.25 | 1 | [TimeField](bits-ui-timefield.md) |
| 0.25 | 2 | [AlertDialog](bits-ui-alertdialog.md), [Dialog](bits-ui-dialog.md) |
| 0.25 | 1 | [MenuCheckboxItem](bits-ui-menucheckboxitem.md) |
| 0.25 | 1 | [FloatingLayerContent](bits-ui-floatinglayercontent.md) |
| 0.25 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.25 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.25 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.26 | 1 | [Accordion](bits-ui-accordion.md) |
| 0.26 | 1 | [Slider](bits-ui-slider.md) |
| 0.26 | 1 | [NavigationMenu](bits-ui-navigationmenu.md) |
| 0.27 | 1 | [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.27 | 1 | [Command](bits-ui-command.md) |
| 0.27 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.27 | 1 | [Collapsible](bits-ui-collapsible.md) |
| 0.27 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.27 | 1 | [DismissibleLayer](bits-ui-dismissiblelayer.md) |
| 0.27 | 1 | [MenuSubContentStatic](bits-ui-menusubcontentstatic.md) |
| 0.27 | 3 | [ContextMenuContent](bits-ui-contextmenucontent.md), [LinkPreviewContent](bits-ui-linkpreviewcontent.md), [MenuSubContent](bits-ui-menusubcontent.md) |
| 0.27 | 1 | [TooltipContent](bits-ui-tooltipcontent.md) |
| 0.27 | 3 | [Calendar](bits-ui-calendar.md), [DateRangeField](bits-ui-daterangefield.md), [RangeCalendar](bits-ui-rangecalendar.md) |
| 0.28 | 1 | [PopoverContent](bits-ui-popovercontent.md) |
| 0.28 | 1 | [ToolbarGroup](bits-ui-toolbargroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/combobox/components/combobox.svelte`
- Read on 2026-12-02
- Fingerprint `12f1c03fdf87`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
