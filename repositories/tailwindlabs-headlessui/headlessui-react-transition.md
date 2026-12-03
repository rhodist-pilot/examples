---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/transition/transition.tsx:Transition
name: Transition
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 73.69
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.6992
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.8572
  resilience: 0.25
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - input-defaults
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/table/Table.tsx:Table
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:Menu
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
  - ant-design/compatible#es/form/Form.js:Form
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e83f67ea0f5c
---

# Transition

[← all components](../../README.md) · 73.7 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Transition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Transition"]{1.000, 0.833, 0.071, 0.800, 0.857, 0.699, 1.000, 1.000, 0.250, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 4 of 6 | 70%, below threshold |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, appear. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 53 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 70% | The component is small enough to read in one sitting. | The component is 483 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 38% | Raw bundle is 34425 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/transition/transition.tsx:416` | `react/exhaustive-deps` | error | React Hook useEffect has missing dependencies: 'start', and 'end' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
NestingContext.Provider
└─ TransitionContext.Provider  text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NestingContext.Provider | — | _not audited_ |
| TransitionContext.Provider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [AppearExample](playground-react-appearexample.md) | 44.5 |
| [Home](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) | 44.8 |
| [Home](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md) | 45.5 |
| [Home](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | 46.4 |
| [Home](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) | 46.5 |
| [Home](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) | 46.5 |
| [Home](playground-react-playgrounds-react-page-examples-popover-popover-home.md) | 49.0 |
| [Home](playground-react-page-examples-transitions-component-examples-modal-1ea94244-home.md) | 49.2 |
| [Home](playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) | 51.2 |
| [App](playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md) | 51.7 |
| [Home](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md) | 52.7 |
| [Home](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) | 52.7 |

## How it compares

```mermaid
quadrantChart
    title Transition
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Transition: [0.93, 0.50] radius: 8, color: #1a7f37
    Table: [0.82, 0.87]
    Menu · headlessui/react: [0.34, 0.56]
    Accordion: [0.30, 0.29]
    RadioGroupItem: [0.25, 0.49]
    Form · ant-design/compatible: [0.20, 0.10]
    PasswordToggleField: [0.12, 0.27]
    FormMessage: [0.09, 0.23]
    FormLabel: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.19 | 1 | [Menu · @headlessui/react](headlessui-react-menu.md) |
| 0.19 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.20 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.20 | 1 | [Form · @ant-design/compatible](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.21 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.21 | 1 | [FormMessage](../radix-ui-primitives/radix-ui-react-form-formmessage.md) |
| 0.21 | 1 | [FormLabel](../radix-ui-primitives/radix-ui-react-form-formlabel.md) |
| 0.21 | 3 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md) |
| 0.21 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.21 | 1 | [MenuSection](headlessui-react-menusection.md) |
| 0.21 | 1 | [ToggleGroupItem](../radix-ui-primitives/radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.21 | 1 | [Tooltip · @headlessui/react](headlessui-react-tooltip.md) |
| 0.21 | 1 | [Legend](headlessui-react-legend.md) |
| 0.21 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.22 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.22 | 1 | [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.22 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.22 | 1 | [PopoverGroup](headlessui-react-popovergroup.md) |
| 0.22 | 1 | [Menu · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.22 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.22 | 1 | [Form · @radix-ui/react-form](../radix-ui-primitives/radix-ui-react-form-form.md) |
| 0.22 | 1 | [Tooltip · @radix-ui/react-tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.23 | 1 | [SwitchGroup](headlessui-react-switchgroup.md) |
| 0.23 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.23 | 1 | [CatchAllPage](playground-react-catchallpage.md) |
| 0.23 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.23 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.23 | 1 | [Portal](headlessui-react-portal.md) |
| 0.23 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.23 | 1 | [Menu · antd](../ant-design-ant-design/antd-menu.md) |
| 0.23 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.23 | 1 | [FormField](../radix-ui-primitives/radix-ui-react-form-formfield.md) |
| 0.23 | 1 | [ThemeEditor](../tusen-ai-naive-ui/naive-ui-themeeditor.md) |
| 0.23 | 1 | [NzGraphNode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphnode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/transition/transition.tsx`
- Read on 2026-12-02
- Fingerprint `e83f67ea0f5c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
