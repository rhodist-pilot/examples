---
component: radix-ui/primitives#packages/react/popper/src/popper.tsx:Popper
name: Popper
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.0
score: 65.83
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.9281
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.8462
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:Tooltip
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:Dialog
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:Popover
  - radix-ui/primitives#packages/react/context-menu/src/context-menu.tsx:ContextMenu
  - radix-ui/primitives#packages/react/dropdown-menu/src/dropdown-menu.tsx:DropdownMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3faa6887e47a
---

# Popper

[← all components](../../README.md) · 65.8 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Popper
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Popper"]{1.000, 0.600, 0.071, 0.400, 0.846, 0.928, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 7 of 8 | 93% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopePopper. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
PopperProvider  text from prop
└─ children     text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Popper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popper: [0.93, 0.50] radius: 8, color: #1a7f37
    Tooltip: [0.82, 0.59]
    Dialog: [0.69, 0.68]
    Popover: [0.60, 0.67]
    ContextMenu +2 tied: [0.43, 0.59]
    ContextMenuSub +2 tied: [0.42, 0.65]
    ScrollArea: [0.41, 0.43]
    Menu · radix-ui/react-menu: [0.17, 0.10]
    MenuSub: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Tooltip](radix-ui-react-tooltip-tooltip.md) |
| 0.15 | 1 | [Dialog](radix-ui-react-dialog-dialog.md) |
| 0.15 | 1 | [Popover](radix-ui-react-popover-popover.md) |
| 0.16 | 3 | [ContextMenu](radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](radix-ui-react-hover-card-hovercard.md) |
| 0.16 | 3 | [ContextMenuSub](radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](radix-ui-react-menubar-menubarsub.md) |
| 0.16 | 1 | [ScrollArea](radix-ui-react-scroll-area-scrollarea.md) |
| 0.17 | 1 | [Menu · @radix-ui/react-menu](radix-ui-react-menu-menu.md) |
| 0.17 | 1 | [MenuSub](radix-ui-react-menu-menusub.md) |
| 0.18 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.21 | 1 | [SliderThumb](radix-ui-react-slider-sliderthumb.md) |
| 0.22 | 1 | [ToastProvider](radix-ui-react-toast-toastprovider.md) |
| 0.22 | 1 | [Select](radix-ui-react-select-select.md) |
| 0.22 | 1 | [TooltipProvider](radix-ui-react-tooltip-tooltipprovider.md) |
| 0.22 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.22 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.22 | 3 | [Checkbox](radix-ui-react-checkbox-checkbox.md), [Radio](radix-ui-react-radio-group-radio.md), [Switch](radix-ui-react-switch-switch.md) |
| 0.23 | 1 | [SliderThumbProvider](radix-ui-react-slider-sliderthumbprovider.md) |
| 0.23 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.23 | 1 | [PasswordToggleField](radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.23 | 1 | [Toast](radix-ui-react-toast-toast.md) |
| 0.23 | 1 | [TooltipPortal](radix-ui-react-tooltip-tooltipportal.md) |
| 0.23 | 1 | [ScrollAreaCorner](radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.23 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.24 | 1 | [PopoverPortal](radix-ui-react-popover-popoverportal.md) |
| 0.24 | 2 | [HoverCardPortal](radix-ui-react-hover-card-hovercardportal.md), [MenuPortal](radix-ui-react-menu-menuportal.md) |
| 0.24 | 3 | [CheckboxProvider](radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](radix-ui-react-switch-switchprovider.md) |
| 0.24 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.25 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.25 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.25 | 1 | [Slider](radix-ui-react-slider-slider.md) |
| 0.25 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/popper/src/popper.tsx`
- Read on 2026-12-02
- Fingerprint `3faa6887e47a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
