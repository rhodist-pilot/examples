---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tooltip/components/tooltip.svelte:Tooltip
name: Tooltip
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 57.99
dimensions:
  accessibility: null
  api-design: 0.2527
  code-quality: 0.9375
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7391
  resilience: 0.3636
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
  - null-tolerance
  - state-coverage
  - style-overrides
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu.svelte:Menu
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/link-preview/components/link-preview.svelte:LinkPreview
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/time-field/components/time-field.svelte:TimeField
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/context-menu/components/context-menu.svelte:ContextMenu
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-sub.svelte:MenuSub
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fda75bfd21d6
---

# Tooltip

[← all components](../../README.md) · 58.0 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Tooltip
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tooltip"]{1.000, 0.253, 0.071, 0.000, 0.739, 0.938, 1.000, 0.364, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 25%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 2 could not be checked | 74% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 36%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: open, triggerId, onOpenChange, onOpenChangeComplete, disabled, delayDuration, disableCloseOnTriggerClick, disableHoverableContent, ignoreNonKeyboardFocus, tether, children. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: open, triggerId, onOpenChange, onOpenChangeComplete, disabled, delayDuration, disableCloseOnTriggerClick, disableHoverableContent, ignoreNonKeyboardFocus, tether, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input defaults | API Design | 36% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 36% | Every optional input can be left out without breaking the component. | Add defensive access for the 7 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
FloatingLayer
└─ slot        slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FloatingLayer](bits-ui-floatinglayer.md) | `#lib/bits/utilities/floating-layer/components/floating-layer.svelte` | 70.3 |

## How it compares

```mermaid
quadrantChart
    title Tooltip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tooltip: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu: [0.82, 0.72]
    LinkPreview: [0.78, 0.77]
    TimeField: [0.69, 0.59]
    ContextMenu: [0.55, 0.65]
    MenuSub +1 tied: [0.39, 0.74]
    AlertDialog +1 tied: [0.35, 0.80]
    TooltipProvider: [0.09, 0.90]
    DatePicker: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [Menu](bits-ui-menu.md) |
| 0.14 | 1 | [LinkPreview](bits-ui-linkpreview.md) |
| 0.15 | 1 | [TimeField](bits-ui-timefield.md) |
| 0.16 | 1 | [ContextMenu](bits-ui-contextmenu.md) |
| 0.17 | 2 | [MenuSub](bits-ui-menusub.md), [Popover](bits-ui-popover.md) |
| 0.17 | 2 | [AlertDialog](bits-ui-alertdialog.md), [Dialog](bits-ui-dialog.md) |
| 0.19 | 1 | [TooltipProvider](bits-ui-tooltipprovider.md) |
| 0.19 | 1 | [DatePicker](bits-ui-datepicker.md) |
| 0.19 | 1 | [DateField](bits-ui-datefield.md) |
| 0.22 | 1 | [DismissibleLayer](bits-ui-dismissiblelayer.md) |
| 0.23 | 1 | [Combobox](bits-ui-combobox.md) |
| 0.23 | 1 | [TextSelectionLayer](bits-ui-textselectionlayer.md) |
| 0.23 | 1 | [Select](bits-ui-select.md) |
| 0.23 | 1 | [Portal](bits-ui-portal.md) |
| 0.23 | 1 | [FloatingLayerContent](bits-ui-floatinglayercontent.md) |
| 0.24 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.24 | 1 | [FocusScope](bits-ui-focusscope.md) |
| 0.24 | 1 | [EscapeLayer](bits-ui-escapelayer.md) |
| 0.24 | 1 | [FloatingLayerAnchor](bits-ui-floatinglayeranchor.md) |
| 0.25 | 1 | [PopperLayerForceMount](bits-ui-popperlayerforcemount.md) |
| 0.25 | 1 | [BitsConfig](bits-ui-bitsconfig.md) |
| 0.25 | 1 | [ScrollArea](docs-scrollarea.md) |
| 0.26 | 1 | [SelectHiddenInput](bits-ui-selecthiddeninput.md) |
| 0.26 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.27 | 1 | [PresenceLayer](bits-ui-presencelayer.md) |
| 0.27 | 1 | [NavigationMenuContentImpl](bits-ui-navigationmenucontentimpl.md) |
| 0.27 | 2 | [Accordion](bits-ui-accordion.md), [CheckboxGroup](bits-ui-checkboxgroup.md) |
| 0.27 | 1 | [ToggleGroup](bits-ui-togglegroup.md) |
| 0.27 | 1 | [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) |
| 0.27 | 1 | [ScrollLock](bits-ui-scrolllock.md) |
| 0.27 | 1 | [Pagination](bits-ui-pagination.md) |
| 0.27 | 1 | [Tabs](bits-ui-tabs.md) |
| 0.27 | 1 | [Menubar](bits-ui-menubar.md) |
| 0.27 | 2 | [Collapsible](bits-ui-collapsible.md), [ToolbarGroup](bits-ui-toolbargroup.md) |
| 0.27 | 2 | [RangeCal](docs-rangecal.md), [RangeCalendarDemo](docs-rangecalendardemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/tooltip/components/tooltip.svelte`
- Read on 2026-12-02
- Fingerprint `fda75bfd21d6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
