---
component: radix-ui/primitives#packages/react/toast/src/toast.tsx:ToastViewport
name: ToastViewport
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.3.1
score: 63.02
dimensions:
  accessibility: 0.8
  api-design: 0.8
  code-quality: 0.727
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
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
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - labels-from-page
  - null-tolerance
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/toast/src/toast.tsx:ToastAction
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:AccordionContent
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuContent
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuIndicator
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuViewport
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 26069e38401b
---

# ToastViewport

[← all components](../../README.md) · 63.0 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ToastViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["ToastViewport"]{0.800, 1.000, 0.800, 0.071, 0.400, 0.757, 0.727, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 76% |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 12 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeToast. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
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

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DismissableLayer.Branch  text from computed  ·  role="region"  ·  aria-label="(dynamic)"
├─ FocusProxy            when hasToasts is true
├─ Collection.Slot
│  └─ Primitive.ol
└─ FocusProxy            when hasToasts is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DismissableLayer.Branch | `@radix-ui/react-dismissable-layer` | _not audited_ |
| FocusProxy | — | _not audited_ |
| Primitive.ol | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ToastViewport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    ToastAction: [0.82, 0.53]
    AccordionContent: [0.73, 0.90]
    NavigationMenuContent +2 tied: [0.67, 0.65]
    NavigationMenuSub: [0.47, 0.65]
    NavigationMenuItem: [0.24, 0.65]
    SelectGroup: [0.15, 0.71]
    NavigationMenuList: [0.13, 0.62]
    SelectContent: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [ToastAction](radix-ui-react-toast-toastaction.md) |
| 0.26 | 1 | [AccordionContent](radix-ui-react-accordion-accordioncontent.md) |
| 0.26 | 3 | [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md), [NavigationMenuIndicator](radix-ui-react-navigation-menu-navigationmenuindicator.md), [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) |
| 0.27 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.28 | 1 | [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) |
| 0.28 | 1 | [SelectGroup](radix-ui-react-select-selectgroup.md) |
| 0.28 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.28 | 1 | [SelectContent](radix-ui-react-select-selectcontent.md) |
| 0.29 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.29 | 1 | [SelectPortal](radix-ui-react-select-selectportal.md) |
| 0.29 | 1 | [TabsList](radix-ui-react-tabs-tabslist.md) |
| 0.30 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |
| 0.30 | 1 | [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) |
| 0.30 | 1 | [A11yRatingDisplay](../leboncoin-spark-web/spark-a11yratingdisplay.md) |
| 0.30 | 1 | [PortalGroup](../tailwindlabs-headlessui/headlessui-react-portalgroup.md) |
| 0.30 | 1 | [ToastProvider](radix-ui-react-toast-toastprovider.md) |
| 0.30 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.30 | 1 | [A11yChip](../leboncoin-spark-web/spark-a11ychip.md) |
| 0.30 | 1 | [A11yDivider](../leboncoin-spark-web/spark-a11ydivider.md) |
| 0.31 | 1 | [Card](../tusen-ai-naive-ui/naive-ui-card.md) |
| 0.31 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.31 | 1 | [A11yToast](../leboncoin-spark-web/spark-a11ytoast.md) |
| 0.31 | 2 | [SelectScrollDownButton](radix-ui-react-select-selectscrolldownbutton.md), [SelectScrollUpButton](radix-ui-react-select-selectscrollupbutton.md) |
| 0.31 | 1 | [NavigationMenuLink](radix-ui-react-navigation-menu-navigationmenulink.md) |
| 0.31 | 1 | [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md) |
| 0.31 | 2 | [ToastDescription](radix-ui-react-toast-toastdescription.md), [ToastTitle](radix-ui-react-toast-toasttitle.md) |
| 0.31 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.31 | 1 | [PopperContent](radix-ui-react-popper-poppercontent.md) |
| 0.31 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.31 | 1 | [Toast](radix-ui-react-toast-toast.md) |
| 0.31 | 1 | [SelectViewport](radix-ui-react-select-selectviewport.md) |
| 0.31 | 1 | [A11yStepper](../leboncoin-spark-web/spark-a11ystepper.md) |
| 0.31 | 1 | [NavBottom](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navbottom.md) |
| 0.31 | 1 | [A11yBreadcrumb](../leboncoin-spark-web/spark-a11ybreadcrumb.md) |
| 0.31 | 1 | [SelectProvider](radix-ui-react-select-selectprovider.md) |
| 0.31 | 1 | [DialogContent](radix-ui-react-dialog-dialogcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/toast/src/toast.tsx`
- Read on 2026-12-02
- Fingerprint `26069e38401b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
