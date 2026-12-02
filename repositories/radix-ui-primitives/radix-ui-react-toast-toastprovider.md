---
component: radix-ui/primitives#packages/react/toast/src/toast.tsx:ToastProvider
name: ToastProvider
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.3.1
score: 62.04
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.727
  composition: 0
  dependencies: 1
  documentation: 0.0714
  i18n: 1
  performance: 0.7575
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 17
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
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuSub
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectProvider
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipPortal
  - radix-ui/primitives#packages/react/tooltip/src/tooltip.tsx:TooltipProvider
  - radix-ui/primitives#packages/react/popover/src/popover.tsx:PopoverPortal
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9f2baa9e2680
---

# ToastProvider

[← all components](../../README.md) · 62.0 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ToastProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToastProvider"]{1.000, 0.600, 0.071, 0.400, 0.757, 0.727, 1.000, 1.000, 0.000, 0.000, 1.000}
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
| Performance | 0.05 | 60% | 4 of 5 | 76% |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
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
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 12 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeToast. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 5% | No function in the component is too complex to follow. | The most complex function scores 29 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 13% | The component is small enough to read in one sitting. | The component is 821 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/toast/src/toast.tsx:314` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Collection.Provider
└─ ToastProviderProvider  text from prop
   └─ children            text from prop  ·  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ToastProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuSub: [0.82, 0.81]
    SelectProvider: [0.75, 0.40]
    TooltipPortal +1 tied: [0.62, 0.80]
    PopoverPortal: [0.43, 0.90]
    HoverCardPortal +1 tied: [0.29, 0.42]
    ToastAction: [0.22, 0.60]
    SelectScrollDownButton +1 tied: [0.10, 0.67]
    SliderThumbProvider: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.17 | 1 | [SelectProvider](radix-ui-react-select-selectprovider.md) |
| 0.17 | 2 | [TooltipPortal](radix-ui-react-tooltip-tooltipportal.md), [TooltipProvider](radix-ui-react-tooltip-tooltipprovider.md) |
| 0.18 | 1 | [PopoverPortal](radix-ui-react-popover-popoverportal.md) |
| 0.19 | 2 | [HoverCardPortal](radix-ui-react-hover-card-hovercardportal.md), [MenuPortal](radix-ui-react-menu-menuportal.md) |
| 0.19 | 1 | [ToastAction](radix-ui-react-toast-toastaction.md) |
| 0.19 | 2 | [SelectScrollDownButton](radix-ui-react-select-selectscrolldownbutton.md), [SelectScrollUpButton](radix-ui-react-select-selectscrollupbutton.md) |
| 0.20 | 1 | [SliderThumbProvider](radix-ui-react-slider-sliderthumbprovider.md) |
| 0.20 | 3 | [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md), [NavigationMenuIndicator](radix-ui-react-navigation-menu-navigationmenuindicator.md), [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) |
| 0.20 | 1 | [SelectPortal](radix-ui-react-select-selectportal.md) |
| 0.22 | 3 | [CheckboxProvider](radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](radix-ui-react-switch-switchprovider.md) |
| 0.22 | 1 | [FormFieldsProvider](../tailwindlabs-headlessui/headlessui-react-formfieldsprovider.md) |
| 0.22 | 1 | [Popper](radix-ui-react-popper-popper.md) |
| 0.22 | 1 | [SelectContent](radix-ui-react-select-selectcontent.md) |
| 0.22 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.22 | 1 | [ThemeSwitcher](../ant-design-antd-style/antd-style-themeswitcher.md) |
| 0.22 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.22 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.23 | 1 | [DialogPortal](radix-ui-react-dialog-dialogportal.md) |
| 0.23 | 1 | [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) |
| 0.23 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.23 | 1 | [RovingFocusGroup](radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.23 | 1 | [ScrollAreaCorner](radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.23 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.23 | 1 | [ProgressBarContentViewDeprecated](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.24 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.24 | 1 | [CommonGroup](../leboncoin-spark-ios/sparkcomponentselectioncontrols-commongroup.md) |
| 0.24 | 1 | [Group](../framer-motion/framer-motion-group.md) |
| 0.24 | 4 | [ContextMenuSub](radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](radix-ui-react-menubar-menubarsub.md), [MenuSub](radix-ui-react-menu-menusub.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/toast/src/toast.tsx`
- Read on 2026-12-02
- Fingerprint `9f2baa9e2680`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
