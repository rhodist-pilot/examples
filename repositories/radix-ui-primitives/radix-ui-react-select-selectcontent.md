---
component: radix-ui/primitives#packages/react/select/src/select.tsx:SelectContent
name: SelectContent
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 2.4.1
score: 63.2
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.5684
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.4679
  resilience: 0
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: null
findings: 18
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - light-dependencies
  - lint-compliance
  - null-tolerance
  - simple-functions
  - small-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectArrow
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectPortal
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuContent
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuIndicator
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuViewport
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f9f3ac62bb48
---

# SelectContent

[← all components](../../README.md) · 63.2 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SelectContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectContent"]{1.000, 0.800, 0.071, 0.780, 0.468, 0.568, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 2 of 5 | 47%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 57%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 20 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeSelect. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 43 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 54563 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1625 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Lint violations | Code Quality | 25% | The component's code meets the organization's lint rules. | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Dependency weight | Performance | 43% | The component delivers little code from outside its own repository. | The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

5 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/react/select/src/select.tsx:456` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `packages/react/select/src/select.tsx:456` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |
| `packages/react/select/src/select.tsx:1235` | `unicorn/no-useless-spread` | error | Using a spread operator here creates a new object unnecessarily. |
| `packages/react/select/src/select.tsx:1547` | `no-unused-vars` | error | Variable 'className' is declared but never used. Unused variables should start with a '_'. |
| `packages/react/select/src/select.tsx:1547` | `no-unused-vars` | error | Variable 'style' is declared but never used. Unused variables should start with a '_'. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Presence  text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Presence | `@radix-ui/react-presence` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SelectContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectContent: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectArrow: [0.82, 0.80]
    SelectPortal: [0.42, 0.60]
    NavigationMenuContent +2 tied: [0.38, 0.90]
    SelectScrollDownButton +1 tied: [0.24, 0.68]
    ToastAction: [0.24, 0.57]
    ScrollAreaScrollbar: [0.13, 0.57]
    ScrollAreaThumb: [0.11, 0.57]
    NavigationMenuSub: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.09 | 1 | [SelectPortal](radix-ui-react-select-selectportal.md) |
| 0.09 | 3 | [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md), [NavigationMenuIndicator](radix-ui-react-navigation-menu-navigationmenuindicator.md), [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) |
| 0.11 | 2 | [SelectScrollDownButton](radix-ui-react-select-selectscrolldownbutton.md), [SelectScrollUpButton](radix-ui-react-select-selectscrollupbutton.md) |
| 0.11 | 1 | [ToastAction](radix-ui-react-toast-toastaction.md) |
| 0.13 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.14 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.14 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.15 | 1 | [SelectGroup](radix-ui-react-select-selectgroup.md) |
| 0.16 | 1 | [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) |
| 0.17 | 1 | [SelectProvider](radix-ui-react-select-selectprovider.md) |
| 0.17 | 1 | [ScrollAreaCorner](radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.18 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.19 | 1 | [Select](radix-ui-react-select-select.md) |
| 0.19 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.20 | 2 | [PopoverAnchor](radix-ui-react-popover-popoveranchor.md), [PopoverArrow](radix-ui-react-popover-popoverarrow.md) |
| 0.20 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.20 | 1 | [SelectLabel](radix-ui-react-select-selectlabel.md) |
| 0.21 | 1 | [DialogOverlay](radix-ui-react-dialog-dialogoverlay.md) |
| 0.21 | 1 | [Toast](radix-ui-react-toast-toast.md) |
| 0.21 | 1 | [PortalGroup](../tailwindlabs-headlessui/headlessui-react-portalgroup.md) |
| 0.21 | 2 | [DialogContent](radix-ui-react-dialog-dialogcontent.md), [PopoverContent](radix-ui-react-popover-popovercontent.md) |
| 0.21 | 1 | [TooltipArrow](radix-ui-react-tooltip-tooltiparrow.md) |
| 0.21 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-react-disclosurepanel.md) |
| 0.21 | 1 | [DialogBackdrop](../tailwindlabs-headlessui/headlessui-react-dialogbackdrop.md) |
| 0.21 | 1 | [DialogPanel](../tailwindlabs-headlessui/headlessui-react-dialogpanel.md) |
| 0.21 | 1 | [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md) |
| 0.22 | 1 | [NavigationMenuLink](radix-ui-react-navigation-menu-navigationmenulink.md) |
| 0.22 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.22 | 1 | [SelectSeparator](radix-ui-react-select-selectseparator.md) |
| 0.22 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.22 | 1 | [ToastProvider](radix-ui-react-toast-toastprovider.md) |
| 0.23 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.23 | 1 | [ToastClose](radix-ui-react-toast-toastclose.md) |
| 0.23 | 1 | [SelectIcon](radix-ui-react-select-selecticon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/select/src/select.tsx`
- Read on 2026-12-02
- Fingerprint `f9f3ac62bb48`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
