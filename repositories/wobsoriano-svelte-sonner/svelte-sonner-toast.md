---
component: wobsoriano/svelte-sonner#dist/Toast.svelte:Toast
name: Toast
repository: wobsoriano/svelte-sonner
origin: installed
owner: sorianorobertc@gmail.com
ownerSource: manifest
version: 1.2.3
score: 59.82
dimensions:
  accessibility: 1
  api-design: 0.1218
  code-quality: 0.6438
  composition: 0.625
  dependencies: 1
  documentation: 0.4375
  i18n: 0
  performance: 1
  resilience: 0.2308
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - few-inputs
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - small-files
  - ssr-compatibility
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-guidance
similar:
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/popover/components/popover-trigger.svelte:PopoverTrigger
  - sveltejs/kit#tests/src/tests/context-menu/context-menu-force-mount-test.svelte:ContextMenuForceMountTest
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-force-mount-test.svelte:DropdownMenuForceMountTest
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/menu/components/menu-trigger.svelte:MenuTrigger
  - sveltejs/kit#tests/src/tests/dropdown-menu/dropdown-menu-test.svelte:DropdownMenuTest
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9a27841d1311
---

# Toast

[← all components](../../README.md) · 59.8 · svelte · wobsoriano/svelte-sonner

**Author:** <sorianorobertc@gmail.com> · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Toast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toast"]{1.000, 1.000, 0.122, 0.438, 0.000, 1.000, 0.644, 1.000, 0.000, 0.231, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 0 of 5 | 12%, below threshold |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 3 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 4 of 7 | 64%, below threshold |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 23%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 26 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: toast, index, expanded, invert, position, visibleToasts, expandByDefault, closeButton, interacting, cancelButtonStyle, actionButtonStyle, duration, descriptionClass, classes, unstyled, loadingIcon, successIcon, errorIcon, warningIcon, closeIcon, infoIcon, defaultRichColors, gap, swipeDirections, closeButtonAriaLabel, pauseWhenPageIsHidden. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: toast, index, expanded, invert, position, visibleToasts, expandByDefault, closeButton, interacting, cancelButtonStyle, actionButtonStyle, duration, descriptionClass, classes, unstyled, loadingIcon, successIcon, errorIcon, warningIcon, closeIcon, infoIcon, defaultRichColors, gap, swipeDirections, closeButtonAriaLabel, pauseWhenPageIsHidden. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input defaults | API Design | 23% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 23% | Every optional input can be left out without breaking the component. | Add defensive access for the 20 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| File size | Code Quality | 53% | The component is small enough to read in one sitting. | The component is 585 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/Toast.svelte:177` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/Toast.svelte:178` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

22 elements, nested 4 deep: 3 interactive, 19 shown only under a condition, and 7 places where it accepts other content. Read from the source code; the component was never run.

```text
li                    aria-live="(dynamic)"  ·  aria-atomic="true"
├─ button             when closeButton is true and toast.component is false and toastType is not 'loading' and closeIcon is provided  ·  aria-label="(dynamic)"
│  └─ slot            slot: closeIcon
├─ Component          when toast.component is true
├─ div                when toast.icon is provided
│  ├─ toast.icon      when toastType is 'loading'
│  ├─ slot            slot: LoadingIcon  ·  when toastType is 'loading'
│  ├─ slot            slot: LoadingIcon  ·  when toastType is not 'loading' and toast.promise is true
│  ├─ toast.icon      when toastType is not 'loading'
│  ├─ slot            slot: successIcon  ·  when toastType is not 'loading'
│  ├─ slot            slot: errorIcon  ·  when toastType is not 'loading'
│  ├─ slot            slot: warningIcon  ·  when toastType is not 'loading'
│  └─ slot            slot: infoIcon  ·  when toastType is not 'loading'
├─ div                when toast.component is false
│  ├─ div
│  │  └─ Title        when toast.title is true
│  └─ div             when toast.description is true
│     └─ Description  when toast.description is not a string
├─ toast.cancel       when toast.cancel is true
├─ button             text from computed  ·  when toast.cancel is true
├─ toast.action       when toast.action is true
└─ button             text from computed  ·  when toast.action is true
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Toaster](svelte-sonner-toaster.md) | 52.9 |

## How it compares

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toast: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverTrigger: [0.82, 0.71]
    ContextMenuForceMountTest +1 tied: [0.40, 0.90]
    MenuTrigger: [0.34, 0.68]
    DropdownMenuTest: [0.19, 0.88]
    ContextMenuTest: [0.18, 0.88]
    NavigationMenuTest: [0.11, 0.79]
    MenubarTrigger +1 tied: [0.11, 0.66]
    NavigationMenuTrigger: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [PopoverTrigger](../huntabyte-bits-ui/bits-ui-popovertrigger.md) |
| 0.44 | 2 | [ContextMenuForceMountTest](../sveltejs-kit/tests-contextmenuforcemounttest.md), [DropdownMenuForceMountTest](../sveltejs-kit/tests-dropdownmenuforcemounttest.md) |
| 0.44 | 1 | [MenuTrigger](../huntabyte-bits-ui/bits-ui-menutrigger.md) |
| 0.44 | 1 | [DropdownMenuTest](../sveltejs-kit/tests-dropdownmenutest.md) |
| 0.44 | 1 | [ContextMenuTest](../sveltejs-kit/tests-contextmenutest.md) |
| 0.45 | 1 | [NavigationMenuTest](../sveltejs-kit/tests-navigationmenutest.md) |
| 0.45 | 2 | [MenubarTrigger](../huntabyte-bits-ui/bits-ui-menubartrigger.md), [SelectTrigger](../huntabyte-bits-ui/bits-ui-selecttrigger.md) |
| 0.45 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.45 | 1 | [PaginationPage](../huntabyte-bits-ui/bits-ui-paginationpage.md) |
| 0.45 | 3 | [TabsTrigger](../huntabyte-bits-ui/bits-ui-tabstrigger.md), [ToggleGroupItem](../huntabyte-bits-ui/bits-ui-togglegroupitem.md), [ToolbarGroupItem](../huntabyte-bits-ui/bits-ui-toolbargroupitem.md) |
| 0.45 | 1 | [Checkbox](../huntabyte-bits-ui/bits-ui-checkbox.md) |
| 0.45 | 1 | [Switch](../huntabyte-bits-ui/bits-ui-switch.md) |
| 0.46 | 4 | [AccordionTrigger](../huntabyte-bits-ui/bits-ui-accordiontrigger.md), [PaginationNextButton](../huntabyte-bits-ui/bits-ui-paginationnextbutton.md), [PaginationPrevButton](../huntabyte-bits-ui/bits-ui-paginationprevbutton.md), [ToolbarButton](../huntabyte-bits-ui/bits-ui-toolbarbutton.md) |
| 0.46 | 2 | [AlertDialogForceMountTest](../sveltejs-kit/tests-alertdialogforcemounttest.md), [DialogForceMountTest](../sveltejs-kit/tests-dialogforcemounttest.md) |
| 0.46 | 1 | [RadioGroupItem](../huntabyte-bits-ui/bits-ui-radiogroupitem.md) |
| 0.46 | 1 | [ComboboxForceMountTest](../sveltejs-kit/tests-comboboxforcemounttest.md) |
| 0.46 | 1 | [TooltipTrigger](../huntabyte-bits-ui/bits-ui-tooltiptrigger.md) |
| 0.46 | 1 | [Toggle](../huntabyte-bits-ui/bits-ui-toggle.md) |
| 0.46 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.46 | 7 | [AlertDialogCancel](../huntabyte-bits-ui/bits-ui-alertdialogcancel.md), [CalendarNextButton](../huntabyte-bits-ui/bits-ui-calendarnextbutton.md), [CalendarPrevButton](../huntabyte-bits-ui/bits-ui-calendarprevbutton.md), [CollapsibleTrigger](../huntabyte-bits-ui/bits-ui-collapsibletrigger.md), [ComboboxTrigger](../huntabyte-bits-ui/bits-ui-comboboxtrigger.md), [DialogClose](../huntabyte-bits-ui/bits-ui-dialogclose.md) and 1 more |
| 0.47 | 1 | [ProgressTracker.Step](../leboncoin-spark-web/spark-ui-components-progresstracker-step.md) |
| 0.47 | 1 | [SelectForceMountTest](../sveltejs-kit/tests-selectforcemounttest.md) |
| 0.47 | 1 | [NzInputWrapper](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputwrapper.md) |
| 0.47 | 1 | [CommandItem](../huntabyte-bits-ui/bits-ui-commanditem.md) |
| 0.47 | 1 | [ComboboxTest](../sveltejs-kit/tests-comboboxtest.md) |
| 0.47 | 1 | [AlertDialogAction](../huntabyte-bits-ui/bits-ui-alertdialogaction.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/Toast.svelte`
- Read on 2026-12-02
- Fingerprint `9a27841d1311`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
