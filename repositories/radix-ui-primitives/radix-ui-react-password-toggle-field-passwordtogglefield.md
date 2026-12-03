---
component: radix-ui/primitives#packages/react/password-toggle-field/src/password-toggle-field.tsx:PasswordToggleField
name: PasswordToggleField
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 0.2.1
score: 67.97
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.785
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5715
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - simple-functions
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/collapsible/src/collapsible.tsx:Collapsible
  - radix-ui/primitives#packages/react/context-menu/src/context-menu.tsx:ContextMenu
  - radix-ui/primitives#packages/react/dropdown-menu/src/dropdown-menu.tsx:DropdownMenu
  - radix-ui/primitives#packages/react/hover-card/src/hover-card.tsx:HoverCard
  - radix-ui/primitives#packages/react/context-menu/src/context-menu.tsx:ContextMenuSub
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 231f448dce4d
---

# PasswordToggleField

[← all components](../../README.md) · 68.0 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PasswordToggleField
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PasswordToggleField"]{1.000, 0.600, 0.143, 0.700, 0.572, 0.785, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 2 | 57%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 79% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopePasswordToggleField. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 14% | The component depends on few packages at run time. | The component declares 9 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 55% | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:255` | `no-unused-vars` | error | Parameter 'onFocus' is declared but never used. Unused parameters should start with a '_'. |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:260` | `no-unused-vars` | error | Parameter 'tabIndex' is declared but never used. Unused parameters should start with a '_'. |
| `packages/react/password-toggle-field/src/password-toggle-field.tsx:459` | `no-unused-vars` | error | Parameter 'children' is declared but never used. Unused parameters should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
PasswordToggleFieldProvider  text from prop
└─ children                  text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title PasswordToggleField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PasswordToggleField: [0.93, 0.50] radius: 8, color: #1a7f37
    Collapsible: [0.82, 0.61]
    ContextMenu +2 tied: [0.65, 0.47]
    ContextMenuSub +2 tied: [0.64, 0.51]
    NzTreeView: [0.63, 0.70]
    Menu · radix-ui/react-menu: [0.23, 0.10]
    AlertDialog: [0.20, 0.58]
    MenuSub: [0.09, 0.10]
    Tooltip · radix-ui/react-tooltip: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.17 | 3 | [ContextMenu](radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](radix-ui-react-hover-card-hovercard.md) |
| 0.17 | 3 | [ContextMenuSub](radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](radix-ui-react-menubar-menubarsub.md) |
| 0.17 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.18 | 1 | [Menu · @radix-ui/react-menu](radix-ui-react-menu-menu.md) |
| 0.18 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.18 | 1 | [MenuSub](radix-ui-react-menu-menusub.md) |
| 0.18 | 1 | [Tooltip · @radix-ui/react-tooltip](radix-ui-react-tooltip-tooltip.md) |
| 0.19 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.20 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.20 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.20 | 1 | [FormField](radix-ui-react-form-formfield.md) |
| 0.20 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.20 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.20 | 1 | [Dialog · @radix-ui/react-dialog](radix-ui-react-dialog-dialog.md) |
| 0.21 | 1 | [Transition](../tailwindlabs-headlessui/headlessui-react-transition.md) |
| 0.21 | 1 | [Popover · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.21 | 1 | [Popover · @radix-ui/react-popover](radix-ui-react-popover-popover.md) |
| 0.22 | 1 | [Form](radix-ui-react-form-form.md) |
| 0.23 | 1 | [FormMessage](radix-ui-react-form-formmessage.md) |
| 0.23 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.23 | 1 | [FormLabel](radix-ui-react-form-formlabel.md) |
| 0.23 | 1 | [Popper](radix-ui-react-popper-popper.md) |
| 0.23 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.23 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.24 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.24 | 1 | [SliderThumb](radix-ui-react-slider-sliderthumb.md) |
| 0.24 | 1 | [Toolbar](radix-ui-react-toolbar-toolbar.md) |
| 0.24 | 1 | [Avatar](radix-ui-react-avatar-avatar.md) |
| 0.24 | 1 | [Upload.Dragger](../ant-design-ant-design/antd-upload-dragger.md) |
| 0.24 | 1 | [NzGraphNode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphnode.md) |
| 0.24 | 1 | [Menubar](radix-ui-react-menubar-menubar.md) |
| 0.24 | 1 | [Card](../leboncoin-spark-web/spark-ui-components-card.md) |
| 0.24 | 1 | [Dialog · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.24 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.25 | 1 | [ScrollArea](radix-ui-react-scroll-area-scrollarea.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/password-toggle-field/src/password-toggle-field.tsx`
- Read on 2026-12-02
- Fingerprint `231f448dce4d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
