---
component: radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuTrigger
name: NavigationMenuTrigger
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.4.1
score: 72.92
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.731
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8305
  resilience: 0
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 14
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
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectItemText
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuList
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectTrigger
  - radix-ui/primitives#packages/react/dropdown-menu/src/dropdown-menu.tsx:DropdownMenuTrigger
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectViewport
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e8ac082bece9
---

# NavigationMenuTrigger

[← all components](../../README.md) · 72.9 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NavigationMenuTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationMenuTrigger"]{1.000, 1.000, 0.800, 0.071, 0.769, 0.831, 0.731, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 4 of 5 | 83% |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 15 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeNavigationMenu. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1149 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 20% | No function in the component is too complex to follow. | The most complex function scores 26 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/navigation-menu/src/navigation-menu.tsx:771` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ Collection.ItemSlot
│  └─ FocusGroupItem
│     └─ Primitive.button           onKeyDown  ·  aria-expanded="(dynamic)"  ·  aria-controls="(dynamic)"
└─ Fragment                         when open is true
   ├─ VisuallyHiddenPrimitive.Root  onFocus  ·  aria-hidden="true"
   └─ span                          when context.viewport is true  ·  aria-owns="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| FocusGroupItem | — | _not audited_ |
| Primitive.button | `@radix-ui/react-primitive` | _not audited_ |
| VisuallyHiddenPrimitive.Root | `@radix-ui/react-visually-hidden` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title NavigationMenuTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavigationMenuTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectItemText: [0.82, 0.10]
    NavigationMenuList: [0.77, 0.13]
    SelectTrigger: [0.77, 0.41]
    DropdownMenuTrigger: [0.70, 0.69]
    SelectViewport: [0.64, 0.34]
    SliderThumbTrigger: [0.19, 0.61]
    MenubarTrigger: [0.17, 0.71]
    SelectSeparator: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [SelectItemText](radix-ui-react-select-selectitemtext.md) |
| 0.36 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.36 | 1 | [SelectTrigger](radix-ui-react-select-selecttrigger.md) |
| 0.36 | 1 | [DropdownMenuTrigger](radix-ui-react-dropdown-menu-dropdownmenutrigger.md) |
| 0.36 | 1 | [SelectViewport](radix-ui-react-select-selectviewport.md) |
| 0.37 | 1 | [SliderThumbTrigger](radix-ui-react-slider-sliderthumbtrigger.md) |
| 0.37 | 1 | [MenubarTrigger](radix-ui-react-menubar-menubartrigger.md) |
| 0.38 | 1 | [SelectSeparator](radix-ui-react-select-selectseparator.md) |
| 0.38 | 1 | [ToastClose](radix-ui-react-toast-toastclose.md) |
| 0.38 | 1 | [PopperContent](radix-ui-react-popper-poppercontent.md) |
| 0.38 | 1 | [TooltipTrigger](radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.39 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-react-popoverbutton.md) |
| 0.39 | 1 | [ContextMenuTrigger](radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.39 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.39 | 2 | [ToastDescription](radix-ui-react-toast-toastdescription.md), [ToastTitle](radix-ui-react-toast-toasttitle.md) |
| 0.39 | 1 | [ScrollAreaViewport](radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.39 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |
| 0.39 | 1 | [SelectItem](radix-ui-react-select-selectitem.md) |
| 0.40 | 1 | [SelectLabel](radix-ui-react-select-selectlabel.md) |
| 0.40 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.40 | 1 | [Datetimerange](../tusen-ai-naive-ui/naive-ui-datetimerange.md) |
| 0.40 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.40 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.40 | 5 | [DateHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-dateheader.md), [DecadeHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-decadeheader.md), [MonthHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-monthheader.md), [QuarterHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-quarterheader.md), [YearHeader](../ng-zorro-ng-zorro-antd/ng-zorro-antd-yearheader.md) |
| 0.40 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.40 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.40 | 1 | [NavigationMenuLink](radix-ui-react-navigation-menu-navigationmenulink.md) |
| 0.40 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.40 | 1 | [FloatingPortal](../mui-base-ui/base-ui-react-floatingportal.md) |
| 0.40 | 1 | [TabsTrigger](radix-ui-react-tabs-tabstrigger.md) |
| 0.40 | 1 | [RovingFocusGroupItem](radix-ui-react-roving-focus-rovingfocusgroupitem.md) |
| 0.40 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.40 | 1 | [NzPopconfirm](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzpopconfirm.md) |
| 0.40 | 1 | [FocusTrap](../tailwindlabs-headlessui/headlessui-react-focustrap.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/navigation-menu/src/navigation-menu.tsx`
- Read on 2026-12-02
- Fingerprint `e8ac082bece9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
