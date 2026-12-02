---
component: radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSubTrigger
name: MenuSubTrigger
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 2.2.1
score: 60.92
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.7263
  composition: 0
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8254
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - radix-ui/primitives#packages/react/menubar/src/menubar.tsx:MenubarTrigger
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipTrigger
  - radix-ui/primitives#packages/react/menubar/src/menubar.tsx:MenubarContent
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSubContent
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/close-button/close-button.tsx:CloseButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 715263daeddf
---

# MenuSubTrigger

[← all components](../../README.md) · 60.9 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MenuSubTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuSubTrigger"]{1.000, 1.000, 0.800, 0.071, 0.000, 0.825, 0.726, 1.000, 0.000, 0.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 17 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeMenu. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 31 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1119 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MenuAnchor
└─ MenuItemImpl  onKeyDown  ·  aria-haspopup="menu"  ·  aria-expanded="(dynamic)"  ·  aria-controls="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [MenuAnchor](radix-ui-react-menu-menuanchor.md) | — | 57.6 |
| MenuItemImpl | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title MenuSubTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenuSubTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    MenubarTrigger: [0.82, 0.90]
    TooltipTrigger: [0.60, 0.85]
    MenubarContent: [0.54, 0.85]
    MenuSubContent: [0.41, 0.52]
    CloseButton: [0.40, 0.57]
    ToggleGroupItem: [0.21, 0.82]
    RadioGroupItemTrigger: [0.17, 0.88]
    Legend: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [MenubarTrigger](radix-ui-react-menubar-menubartrigger.md) |
| 0.23 | 1 | [TooltipTrigger](radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.24 | 1 | [MenubarContent](radix-ui-react-menubar-menubarcontent.md) |
| 0.24 | 1 | [MenuSubContent](radix-ui-react-menu-menusubcontent.md) |
| 0.24 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.25 | 1 | [ToggleGroupItem](radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.25 | 1 | [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.26 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.26 | 1 | [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) |
| 0.26 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.26 | 1 | [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md) |
| 0.26 | 1 | [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.26 | 1 | [MenuRadioItem](radix-ui-react-menu-menuradioitem.md) |
| 0.26 | 1 | [MenuCheckboxItem](radix-ui-react-menu-menucheckboxitem.md) |
| 0.26 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.26 | 1 | [OneTimePasswordFieldHiddenInput](radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.27 | 1 | [FormControl](radix-ui-react-form-formcontrol.md) |
| 0.27 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.27 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.27 | 1 | [MenuItem](radix-ui-react-menu-menuitem.md) |
| 0.27 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.27 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-react-tabpanel.md) |
| 0.27 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.27 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.27 | 1 | [Progress](radix-ui-react-progress-progress.md) |
| 0.27 | 1 | [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.28 | 13 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 7 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/menu/src/menu.tsx`
- Read on 2026-12-02
- Fingerprint `715263daeddf`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
