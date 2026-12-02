---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/combobox/components/combobox-input.svelte:ComboboxInput
name: ComboboxInput
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 65.23
dimensions:
  accessibility: 1
  api-design: 0.4143
  code-quality: 0.9375
  composition: 0.8
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.6529
  resilience: 0.4
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - form-integration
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
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-input.svelte:CommandInput
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/navigation-menu/components/navigation-menu-viewport.svelte:NavigationMenuViewport
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-thumb.svelte:ScrollAreaThumb
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-corner.svelte:ScrollAreaCorner
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/date-picker/components/date-picker-content.svelte:DatePickerContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d64e87abb56a
---

# ComboboxInput

[← all components](../../README.md) · 65.2 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ComboboxInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ComboboxInput"]{1.000, 1.000, 0.414, 0.071, 0.000, 0.653, 0.938, 1.000, 0.400, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 41%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 65% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, defaultValue, clearOnDeselect. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: id, ref, child, defaultValue, clearOnDeselect. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 39% | The component delivers little code from outside its own repository. | The component delivers 158.2 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Input defaults | API Design | 40% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
FloatingLayer.Anchor
├─ slot               slot: child  ·  when child is true
└─ input              when child is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FloatingLayer.Anchor | `#lib/bits/utilities/floating-layer/index.js` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ComboboxInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComboboxInput: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandInput: [0.82, 0.63]
    NavigationMenuViewport: [0.33, 0.10]
    ScrollAreaThumb: [0.27, 0.27]
    ScrollAreaCorner: [0.21, 0.16]
    DatePickerContent +2 tied: [0.19, 0.16]
    MenubarTrigger +1 tied: [0.10, 0.58]
    MenuArrow +2 tied: [0.10, 0.49]
    MenubarContent +1 tied: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [CommandInput](bits-ui-commandinput.md) |
| 0.23 | 1 | [NavigationMenuViewport](bits-ui-navigationmenuviewport.md) |
| 0.23 | 1 | [ScrollAreaThumb](bits-ui-scrollareathumb.md) |
| 0.23 | 1 | [ScrollAreaCorner](bits-ui-scrollareacorner.md) |
| 0.23 | 3 | [DatePickerContent](bits-ui-datepickercontent.md), [DatePickerContentStatic](bits-ui-datepickercontentstatic.md), [FloatingLayerArrow](bits-ui-floatinglayerarrow.md) |
| 0.24 | 2 | [MenubarTrigger](bits-ui-menubartrigger.md), [SelectTrigger](bits-ui-selecttrigger.md) |
| 0.24 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |
| 0.24 | 2 | [MenubarContent](bits-ui-menubarcontent.md), [MenubarContentStatic](bits-ui-menubarcontentstatic.md) |
| 0.24 | 1 | [MenuTrigger](bits-ui-menutrigger.md) |
| 0.24 | 1 | [PresenceLayer](bits-ui-presencelayer.md) |
| 0.25 | 1 | [AvatarImage](bits-ui-avatarimage.md) |
| 0.25 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.25 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.25 | 1 | [NavigationMenuIndicator](bits-ui-navigationmenuindicator.md) |
| 0.25 | 1 | [ToolbarLink](bits-ui-toolbarlink.md) |
| 0.25 | 1 | [EscapeLayer](bits-ui-escapelayer.md) |
| 0.25 | 1 | [PopoverTrigger](bits-ui-popovertrigger.md) |
| 0.25 | 1 | [FloatingLayerAnchor](bits-ui-floatinglayeranchor.md) |
| 0.25 | 1 | [NavigationMenuContent](bits-ui-navigationmenucontent.md) |
| 0.26 | 7 | [AlertDialogCancel](bits-ui-alertdialogcancel.md), [CalendarNextButton](bits-ui-calendarnextbutton.md), [CalendarPrevButton](bits-ui-calendarprevbutton.md), [CollapsibleTrigger](bits-ui-collapsibletrigger.md), [ComboboxTrigger](bits-ui-comboboxtrigger.md), [DialogClose](bits-ui-dialogclose.md) and 1 more |
| 0.26 | 1 | [RadioGroupItem](bits-ui-radiogroupitem.md) |
| 0.26 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.26 | 6 | [AccordionTrigger](bits-ui-accordiontrigger.md), [AlertDialogAction](bits-ui-alertdialogaction.md), [PaginationNextButton](bits-ui-paginationnextbutton.md), [PaginationPrevButton](bits-ui-paginationprevbutton.md), [PopoverClose](bits-ui-popoverclose.md), [ToolbarButton](bits-ui-toolbarbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/combobox/components/combobox-input.svelte`
- Read on 2026-12-02
- Fingerprint `d64e87abb56a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
