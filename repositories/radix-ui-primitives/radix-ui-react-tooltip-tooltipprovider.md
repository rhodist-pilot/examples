---
component: radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipProvider
name: TooltipProvider
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.1
score: 68.11
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.8805
  composition: 0
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.8103
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipPortal
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverPortal
  - radix-ui/primitives#packages/react/hover-card/src/hover-card.tsx:HoverCardPortal
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuPortal
  - radix-ui/primitives#packages/react/dialog/src/dialog.tsx:DialogPortal
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e85240c25770
---

# TooltipProvider

[← all components](../../README.md) · 68.1 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TooltipProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TooltipProvider"]{1.000, 0.600, 0.071, 0.700, 0.810, 0.880, 1.000, 1.000, 0.000, 0.000, 1.000}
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
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 81% |
| Code Quality | 0.08 | 70% | 7 of 8 | 88% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeTooltip. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 42% | The component is small enough to read in one sitting. | The component is 651 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/tooltip/src/tooltip.tsx:588` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
TooltipProviderContextProvider  text from prop
└─ children                     text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TooltipProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TooltipProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    TooltipPortal: [0.82, 0.50]
    PopoverPortal: [0.67, 0.60]
    HoverCardPortal +1 tied: [0.57, 0.10]
    DialogPortal: [0.21, 0.62]
    ThemeSwitcher: [0.18, 0.14]
    AntdProvider +1 tied: [0.13, 0.67]
    PopoverGroup: [0.09, 0.73]
    SwitchGroup: [0.08, 0.78]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.07 | 1 | [TooltipPortal](radix-ui-react-tooltip-tooltipportal.md) |
| 0.08 | 1 | [PopoverPortal](radix-ui-react-popover-popoverportal.md) |
| 0.10 | 2 | [HoverCardPortal](radix-ui-react-hover-card-hovercardportal.md), [MenuPortal](radix-ui-react-menu-menuportal.md) |
| 0.14 | 1 | [DialogPortal](radix-ui-react-dialog-dialogportal.md) |
| 0.14 | 1 | [ThemeSwitcher](../ant-design-antd-style/antd-style-themeswitcher.md) |
| 0.15 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.15 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.15 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.15 | 1 | [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.15 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.16 | 3 | [ContextMenuSub](radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](radix-ui-react-menubar-menubarsub.md) |
| 0.17 | 1 | [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.17 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.17 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.17 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.17 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.17 | 1 | [Tooltip](radix-ui-react-tooltip-tooltip.md) |
| 0.17 | 1 | [ToastProvider](radix-ui-react-toast-toastprovider.md) |
| 0.18 | 1 | [MenuSub](radix-ui-react-menu-menusub.md) |
| 0.18 | 1 | [Upload.Dragger](../ant-design-ant-design/antd-upload-dragger.md) |
| 0.18 | 1 | [Dialog](radix-ui-react-dialog-dialog.md) |
| 0.18 | 1 | [Popover](radix-ui-react-popover-popover.md) |
| 0.18 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.18 | 1 | [MenubarMenu](radix-ui-react-menubar-menubarmenu.md) |
| 0.18 | 4 | [Menu.Group](../leboncoin-spark-web/spark-ui-components-menu-group.md), [Menu.Portal](../leboncoin-spark-web/spark-ui-components-menu-portal.md), [Menu.Positioner](../leboncoin-spark-web/spark-ui-components-menu-positioner.md), [Menu.RadioGroup](../leboncoin-spark-web/spark-ui-components-menu-radiogroup.md) |
| 0.19 | 4 | [AlertDialogPortal](radix-ui-react-alert-dialog-alertdialogportal.md), [ContextMenuPortal](radix-ui-react-context-menu-contextmenuportal.md), [DropdownMenuPortal](radix-ui-react-dropdown-menu-dropdownmenuportal.md), [MenubarPortal](radix-ui-react-menubar-menubarportal.md) |
| 0.19 | 3 | [ContextMenu](radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](radix-ui-react-hover-card-hovercard.md) |
| 0.19 | 1 | [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/tooltip/src/tooltip.tsx`
- Read on 2026-12-02
- Fingerprint `e85240c25770`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
