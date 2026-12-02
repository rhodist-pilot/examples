---
component: radix-ui/primitives#packages/react/one-time-password-field/src/one-time-password-field.tsx:OneTimePasswordField
name: OneTimePasswordField
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 0.2.1
score: 74.31
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.6853
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.7868
  resilience: 0
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - few-todos
  - input-defaults
  - input-documentation
  - null-tolerance
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tree-view/tree-view.ts:NzTreeView
  - radix-ui/primitives#packages/react/collapsible/src/collapsible.tsx:Collapsible
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuSub
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:Menu
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/popover/popover.tsx:Popover
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e31d65086dde
---

# OneTimePasswordField

[← all components](../../README.md) · 74.3 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title OneTimePasswordField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["OneTimePasswordField"]{1.000, 1.000, 0.800, 0.143, 0.740, 0.787, 0.685, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 4 of 5 | 79% |
| Code Quality | 0.08 | 70% | 5 of 8 | 69%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 12 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeOneTimePasswordField. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 59 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Deferred work | Code Quality | 20% | The component's source records little deferred work in comments. | Resolve or file issues for the 4 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| File size | Code Quality | 21% | The component is small enough to read in one sitting. | The component is 774 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/one-time-password-field/src/one-time-password-field.tsx:476` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
OneTimePasswordFieldContext
└─ Collection.Provider
   └─ Collection.Slot
      └─ RovingFocusGroup.Root
         └─ Primitive.Root.div  text from prop  ·  role="group"
            └─ children         text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.Root.div | `@radix-ui/react-primitive` | _not audited_ |
| RovingFocusGroup.Root | `@radix-ui/react-roving-focus` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title OneTimePasswordField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    OneTimePasswordField: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTreeView: [0.82, 0.55]
    Collapsible: [0.71, 0.48]
    MenuSub: [0.68, 0.10]
    Menu · radix-ui/react-menu: [0.58, 0.10]
    Popover · headlessui/react: [0.32, 0.41]
    Slider: [0.25, 0.49]
    ContextMenu +2 tied: [0.12, 0.36]
    Menu · headlessui/react: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.23 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.23 | 1 | [MenuSub](radix-ui-react-menu-menusub.md) |
| 0.24 | 1 | [Menu · @radix-ui/react-menu](radix-ui-react-menu-menu.md) |
| 0.24 | 1 | [Popover · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.24 | 1 | [Slider](radix-ui-react-slider-slider.md) |
| 0.25 | 3 | [ContextMenu](radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](radix-ui-react-hover-card-hovercard.md) |
| 0.25 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.25 | 1 | [Menubar](radix-ui-react-menubar-menubar.md) |
| 0.25 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.26 | 1 | [Tooltip · @radix-ui/react-tooltip](radix-ui-react-tooltip-tooltip.md) |
| 0.26 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.26 | 3 | [ContextMenuSub](radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](radix-ui-react-menubar-menubarsub.md) |
| 0.27 | 1 | [Toolbar](radix-ui-react-toolbar-toolbar.md) |
| 0.27 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.27 | 1 | [PasswordToggleField](radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.27 | 1 | [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) |
| 0.27 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.27 | 1 | [AccordionTrigger](radix-ui-react-accordion-accordiontrigger.md) |
| 0.27 | 1 | [Popover · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.27 | 1 | [Popover · @radix-ui/react-popover](radix-ui-react-popover-popover.md) |
| 0.28 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.28 | 1 | [MenuContent](radix-ui-react-menu-menucontent.md) |
| 0.28 | 1 | [AccordionItem](radix-ui-react-accordion-accordionitem.md) |
| 0.28 | 2 | [HoverCardPortal](radix-ui-react-hover-card-hovercardportal.md), [MenuPortal](radix-ui-react-menu-menuportal.md) |
| 0.28 | 1 | [Field](../tailwindlabs-headlessui/headlessui-react-field.md) |
| 0.28 | 1 | [RadioGroup](radix-ui-react-radio-group-radiogroup.md) |
| 0.28 | 1 | [Upload.Dragger](../ant-design-ant-design/antd-upload-dragger.md) |
| 0.28 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.29 | 1 | [TooltipPortal](radix-ui-react-tooltip-tooltipportal.md) |
| 0.29 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.29 | 1 | [Dialog](radix-ui-react-dialog-dialog.md) |
| 0.29 | 1 | [Avatar](radix-ui-react-avatar-avatar.md) |
| 0.29 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.29 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-generic-avatargroup-avatargroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/one-time-password-field/src/one-time-password-field.tsx`
- Read on 2026-12-02
- Fingerprint `e31d65086dde`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
