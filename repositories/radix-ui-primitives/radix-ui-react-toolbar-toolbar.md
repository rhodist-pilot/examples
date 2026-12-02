---
component: radix-ui/primitives#packages/react/toolbar/src/toolbar.tsx:Toolbar
name: Toolbar
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.2.1
score: 76.58
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.9121
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:Menu
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
  - radix-ui/primitives#packages/react/menubar/src/menubar.tsx:Menubar
  - radix-ui/primitives#packages/react/collapsible/src/collapsible.tsx:Collapsible
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ea8bf3f5bf64
---

# Toolbar

[← all components](../../README.md) · 76.6 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Toolbar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Toolbar"]{1.000, 1.000, 0.800, 0.071, 0.700, 0.912, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 4 of 5 | 91% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeToolbar. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ToolbarProvider
└─ RovingFocusGroup.Root
   └─ Primitive.div       role="toolbar"  ·  aria-orientation="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.div | `@radix-ui/react-primitive` | _not audited_ |
| RovingFocusGroup.Root | `@radix-ui/react-roving-focus` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Toolbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Toolbar: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.82, 0.29]
    Menu · headlessui/react: [0.80, 0.36]
    RadioGroupItem: [0.64, 0.45]
    Menubar: [0.26, 0.43]
    Collapsible: [0.25, 0.39]
    AlertDialog: [0.25, 0.30]
    NzTreeView: [0.24, 0.51]
    Tooltip: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.16 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.16 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.18 | 1 | [Menubar](radix-ui-react-menubar-menubar.md) |
| 0.18 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.18 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.18 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.19 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.20 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.20 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.21 | 1 | [Popover](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.21 | 1 | [Avatar](radix-ui-react-avatar-avatar.md) |
| 0.21 | 1 | [SliderThumb](radix-ui-react-slider-sliderthumb.md) |
| 0.21 | 1 | [Dialog](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.21 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.22 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |
| 0.22 | 1 | [Slider](radix-ui-react-slider-slider.md) |
| 0.22 | 1 | [DropdownMenuContent](radix-ui-react-dropdown-menu-dropdownmenucontent.md) |
| 0.23 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.23 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.23 | 3 | [Checkbox](radix-ui-react-checkbox-checkbox.md), [Radio](radix-ui-react-radio-group-radio.md), [Switch](radix-ui-react-switch-switch.md) |
| 0.23 | 1 | [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.23 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.23 | 3 | [ContextMenu](radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](radix-ui-react-hover-card-hovercard.md) |
| 0.23 | 1 | [Fieldset](../tailwindlabs-headlessui/headlessui-react-fieldset.md) |
| 0.23 | 1 | [Menu · @radix-ui/react-menu](radix-ui-react-menu-menu.md) |
| 0.23 | 1 | [MenuItem](../tailwindlabs-headlessui/headlessui-react-menuitem.md) |
| 0.23 | 8 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 2 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/toolbar/src/toolbar.tsx`
- Read on 2026-12-02
- Fingerprint `ea8bf3f5bf64`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
