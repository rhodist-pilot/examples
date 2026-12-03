---
component: radix-ui/primitives#packages/react/scroll-area/src/scroll-area.tsx:ScrollArea
name: ScrollArea
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.0
score: 62.42
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.725
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.5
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
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - small-files
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/tabs/src/tabs.tsx:Tabs
  - radix-ui/primitives#packages/react/slider/src/slider.tsx:SliderThumb
  - radix-ui/primitives#packages/react/popper/src/popper.tsx:Popper
  - radix-ui/primitives#packages/react/checkbox/src/checkbox.tsx:Checkbox
  - radix-ui/primitives#packages/react/radio-group/src/radio.tsx:Radio
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1ecf91d12224
---

# ScrollArea

[← all components](../../README.md) · 62.4 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollArea
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ScrollArea"]{1.000, 0.800, 0.071, 0.400, 0.500, 0.725, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 73% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 11 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeScrollArea. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 993 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 40% | Raw bundle is 33884 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/scroll-area/src/scroll-area.tsx:338` | `no-unused-expressions` | error | Expected expression to be used |
| `packages/react/scroll-area/src/scroll-area.tsx:340` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ScrollAreaProvider
└─ Primitive.div    1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Primitive.div** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.div | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ScrollArea
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollArea: [0.93, 0.50] radius: 8, color: #1a7f37
    Tabs: [0.82, 0.79]
    SliderThumb: [0.46, 0.65]
    Popper: [0.43, 0.53]
    Checkbox +2 tied: [0.28, 0.36]
    Collapsible: [0.14, 0.79]
    Select: [0.13, 0.55]
    NzTreeView: [0.09, 0.90]
    Toast: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [Tabs](radix-ui-react-tabs-tabs.md) |
| 0.16 | 1 | [SliderThumb](radix-ui-react-slider-sliderthumb.md) |
| 0.16 | 1 | [Popper](radix-ui-react-popper-popper.md) |
| 0.17 | 3 | [Checkbox](radix-ui-react-checkbox-checkbox.md), [Radio](radix-ui-react-radio-group-radio.md), [Switch](radix-ui-react-switch-switch.md) |
| 0.19 | 1 | [Collapsible](radix-ui-react-collapsible-collapsible.md) |
| 0.19 | 1 | [Select](radix-ui-react-select-select.md) |
| 0.19 | 1 | [NzTreeView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.19 | 1 | [Toast](radix-ui-react-toast-toast.md) |
| 0.20 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.20 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.21 | 1 | [Slider](radix-ui-react-slider-slider.md) |
| 0.21 | 1 | [RadioGroupItem](radix-ui-react-radio-group-radiogroupitem.md) |
| 0.22 | 1 | [Accordion](radix-ui-react-accordion-accordion.md) |
| 0.22 | 1 | [Menu](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.22 | 1 | [NavigationMenu](radix-ui-react-navigation-menu-navigationmenu.md) |
| 0.23 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.23 | 1 | [AlertDialog](radix-ui-react-alert-dialog-alertdialog.md) |
| 0.23 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.23 | 1 | [ScrollAreaCorner](radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.23 | 1 | [ScrollAreaViewport](radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.23 | 1 | [Tooltip · @radix-ui/react-tooltip](radix-ui-react-tooltip-tooltip.md) |
| 0.23 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.24 | 1 | [Avatar](radix-ui-react-avatar-avatar.md) |
| 0.24 | 1 | [Dialog · @radix-ui/react-dialog](radix-ui-react-dialog-dialog.md) |
| 0.24 | 1 | [PopperContent](radix-ui-react-popper-poppercontent.md) |
| 0.24 | 1 | [Popover](radix-ui-react-popover-popover.md) |
| 0.24 | 1 | [Dialog · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.24 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.24 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.24 | 1 | [SelectContent](radix-ui-react-select-selectcontent.md) |
| 0.24 | 3 | [ContextMenu](radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](radix-ui-react-hover-card-hovercard.md) |
| 0.24 | 3 | [ContextMenuSub](radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](radix-ui-react-menubar-menubarsub.md) |
| 0.25 | 1 | [PasswordToggleField](radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.25 | 1 | [Table](../ant-design-ant-design/antd-table.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/scroll-area/src/scroll-area.tsx`
- Read on 2026-12-02
- Fingerprint `1ecf91d12224`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
