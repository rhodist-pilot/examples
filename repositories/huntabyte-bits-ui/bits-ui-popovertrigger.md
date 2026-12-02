---
component: huntabyte/bits-ui#packages/bits-ui/src/lib/bits/popover/components/popover-trigger.svelte:PopoverTrigger
name: PopoverTrigger
repository: huntabyte/bits-ui
origin: written
owner: Hunter Johnston
ownerSource: manifest
version: 2.22.0
score: 68.25
dimensions:
  accessibility: 1
  api-design: 0.4445
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7057
  resilience: 0.6667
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
  - light-dependencies
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-trigger.svelte:MenuTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menubar/components/menubar-trigger.svelte:MenubarTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/select/components/select-trigger.svelte:SelectTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/tabs/components/tabs-trigger.svelte:TabsTrigger
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/toggle-group/components/toggle-group-item.svelte:ToggleGroupItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9b431c76bc96
---

# PopoverTrigger

[← all components](../../README.md) · 68.3 · svelte · huntabyte/bits-ui

**Author:** `Hunter Johnston` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title PopoverTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["PopoverTrigger"]{1.000, 1.000, 0.445, 0.071, 0.000, 0.706, 0.938, 1.000, 0.667, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 5 | 44%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 3 · 2 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, id, ref, type, disabled, openOnHover, openDelay, closeDelay. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, child, id, ref, type, disabled, openOnHover, openDelay, closeDelay. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 55% | The component delivers little code from outside its own repository. | The component delivers 83.2 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 57% | The component depends on few packages at run time. | The component declares 6 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
FloatingLayerAnchor
├─ slot              slot: child  ·  when child is true
└─ button            when child is false
   └─ slot           slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FloatingLayerAnchor](bits-ui-floatinglayeranchor.md) | `#lib/bits/utilities/floating-layer/components/floating-layer-anchor.svelte` | 59.2 |

## How it compares

```mermaid
quadrantChart
    title PopoverTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuTrigger: [0.82, 0.28]
    MenubarTrigger +1 tied: [0.63, 0.12]
    TabsTrigger +2 tied: [0.37, 0.34]
    PaginationPage: [0.36, 0.34]
    AccordionTrigger +3 tied: [0.33, 0.44]
    RadioGroupItem: [0.27, 0.21]
    AlertDialogCancel +6 tied: [0.21, 0.30]
    AlertDialogAction +1 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [MenuTrigger](bits-ui-menutrigger.md) |
| 0.09 | 2 | [MenubarTrigger](bits-ui-menubartrigger.md), [SelectTrigger](bits-ui-selecttrigger.md) |
| 0.12 | 3 | [TabsTrigger](bits-ui-tabstrigger.md), [ToggleGroupItem](bits-ui-togglegroupitem.md), [ToolbarGroupItem](bits-ui-toolbargroupitem.md) |
| 0.12 | 1 | [PaginationPage](bits-ui-paginationpage.md) |
| 0.13 | 4 | [AccordionTrigger](bits-ui-accordiontrigger.md), [PaginationNextButton](bits-ui-paginationnextbutton.md), [PaginationPrevButton](bits-ui-paginationprevbutton.md), [ToolbarButton](bits-ui-toolbarbutton.md) |
| 0.13 | 1 | [RadioGroupItem](bits-ui-radiogroupitem.md) |
| 0.14 | 7 | [AlertDialogCancel](bits-ui-alertdialogcancel.md), [CalendarNextButton](bits-ui-calendarnextbutton.md), [CalendarPrevButton](bits-ui-calendarprevbutton.md), [CollapsibleTrigger](bits-ui-collapsibletrigger.md), [ComboboxTrigger](bits-ui-comboboxtrigger.md), [DialogClose](bits-ui-dialogclose.md) and 1 more |
| 0.16 | 2 | [AlertDialogAction](bits-ui-alertdialogaction.md), [PopoverClose](bits-ui-popoverclose.md) |
| 0.16 | 1 | [Toggle](bits-ui-toggle.md) |
| 0.17 | 1 | [TooltipTrigger](bits-ui-tooltiptrigger.md) |
| 0.18 | 1 | [Switch](bits-ui-switch.md) |
| 0.19 | 1 | [Checkbox](bits-ui-checkbox.md) |
| 0.19 | 1 | [MenuSubTrigger](bits-ui-menusubtrigger.md) |
| 0.20 | 1 | [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) |
| 0.21 | 1 | [ContextMenuTrigger](bits-ui-contextmenutrigger.md) |
| 0.22 | 1 | [MenuRadioItem](bits-ui-menuradioitem.md) |
| 0.22 | 3 | [MenuItem](bits-ui-menuitem.md), [Meter](bits-ui-meter.md), [Progress](bits-ui-progress.md) |
| 0.22 | 1 | [ScrollArea](bits-ui-scrollarea.md) |
| 0.22 | 1 | [AccordionItem](bits-ui-accordionitem.md) |
| 0.22 | 1 | [SelectItem](bits-ui-selectitem.md) |
| 0.22 | 5 | [AccordionContent](bits-ui-accordioncontent.md), [CollapsibleContent](bits-ui-collapsiblecontent.md), [CommandGroup](bits-ui-commandgroup.md), [Separator](bits-ui-separator.md), [Toolbar](bits-ui-toolbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/bits-ui/src/lib/bits/popover/components/popover-trigger.svelte`
- Read on 2026-12-02
- Fingerprint `9b431c76bc96`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
