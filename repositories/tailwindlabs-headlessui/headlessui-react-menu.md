---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:Menu
name: Menu
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 72.83
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.7285
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.3018
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - light-dependencies
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/tooltip/tooltip.tsx:Tooltip
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialog
  - NG-ZORRO/ng-zorro-antd#components/tree-view/tree-view.ts:NzTreeView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 353cab1be793
---

# Menu

[← all components](../../README.md) · 72.8 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Menu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Menu"]{1.000, 0.600, 0.071, 0.740, 0.302, 0.729, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 5 | 30%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __demoMode. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 34 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 121042 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 17394 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: __demoMode. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Dependency weight | Performance | 25% | The component delivers little code from outside its own repository. | The component delivers 304.2 KB of code from outside its repository, most of it from @floating-ui/react, @react-aria/interactions, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| File size | Code Quality | 28% | The component is small enough to read in one sitting. | The component is 734 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-react/src/components/menu/menu.tsx:260` | `react/exhaustive-deps` | error | React Hook useCallback has a missing dependency: 'machine' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
FloatingProvider
└─ MenuContext.Provider
   └─ OpenClosedProvider  text from i18n
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [FloatingProvider](headlessui-react-floatingprovider.md) | `../../internal/floating` | 66.0 |
| MenuContext.Provider | `./menu-machine-glue` | _not audited_ |
| [OpenClosedProvider](headlessui-react-openclosedprovider.md) | `../../internal/open-closed` | 68.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Home](playground-react-playgrounds-react-page-examples-menu-menu-with-floating-ui-home.md) | 50.9 |
| [App](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) | 51.6 |
| [Home](playground-react-playgrounds-react-page-examples-menu-menu-with-popper-home.md) | 52.9 |
| [Home](playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) | 53.1 |
| [ExampleMenu](playground-react-examplemenu.md) | 53.6 |
| [Home](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) | 53.6 |
| [Home](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) | 54.0 |
| [Home](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) | 54.7 |

## How it compares

```mermaid
quadrantChart
    title Menu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Menu: [0.93, 0.50] radius: 8, color: #1a7f37
    Accordion: [0.82, 0.42]
    RadioGroupItem: [0.52, 0.59]
    Tooltip: [0.49, 0.22]
    AlertDialog: [0.29, 0.43]
    NzTreeView: [0.23, 0.66]
    Popover: [0.15, 0.40]
    Collapsible: [0.14, 0.53]
    Table: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.09 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.09 | 1 | [Tooltip](headlessui-react-tooltip.md) |
| 0.11 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.12 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.13 | 1 | [Popover](headlessui-react-popover.md) |
| 0.13 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.13 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.15 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.15 | 1 | [Dialog](headlessui-react-dialog.md) |
| 0.15 | 1 | [Menubar](../radix-ui-primitives/radix-ui-react-menubar-menubar.md) |
| 0.16 | 1 | [Toolbar](../radix-ui-primitives/radix-ui-react-toolbar-toolbar.md) |
| 0.16 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.16 | 1 | [Portal](headlessui-react-portal.md) |
| 0.17 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.17 | 1 | [Tabs](../radix-ui-primitives/radix-ui-react-tabs-tabs.md) |
| 0.17 | 2 | [Field](headlessui-react-field.md), [Fieldset](headlessui-react-fieldset.md) |
| 0.17 | 1 | [MenuItem](headlessui-react-menuitem.md) |
| 0.18 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.18 | 1 | [OneTimePasswordFieldInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.18 | 1 | [ToolbarToggleItem](../radix-ui-primitives/radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.18 | 2 | [HoverCardContent](../radix-ui-primitives/radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](../radix-ui-primitives/radix-ui-react-menu-menuradiogroup.md) |
| 0.18 | 1 | [MenuContent](../radix-ui-primitives/radix-ui-react-menu-menucontent.md) |
| 0.18 | 3 | [Checkbox](../radix-ui-primitives/radix-ui-react-checkbox-checkbox.md), [Radio](../radix-ui-primitives/radix-ui-react-radio-group-radio.md), [Switch](../radix-ui-primitives/radix-ui-react-switch-switch.md) |
| 0.19 | 1 | [CollapsibleContent](../radix-ui-primitives/radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.19 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.19 | 8 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) and 2 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/menu/menu.tsx`
- Read on 2026-12-02
- Fingerprint `353cab1be793`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
