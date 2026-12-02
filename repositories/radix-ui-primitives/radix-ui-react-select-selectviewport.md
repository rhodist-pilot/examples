---
component: radix-ui/primitives#packages/react/select/src/select.tsx:SelectViewport
name: SelectViewport
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 2.4.1
score: 70.58
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.5684
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.5558
  resilience: 0
  security: 1
  testing: 0.78
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - lint-compliance
  - null-tolerance
  - simple-functions
  - small-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuList
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectLabel
  - radix-ui/primitives#packages/react/popper/src/popper.tsx:PopperContent
  - radix-ui/primitives#packages/react/scroll-area/src/scroll-area.tsx:ScrollAreaViewport
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectSeparator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5d2b33e22966
---

# SelectViewport

[← all components](../../README.md) · 70.6 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SelectViewport
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectViewport"]{1.000, 1.000, 0.800, 0.071, 0.780, 0.556, 0.568, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 78% |
| Performance | 0.05 | 60% | 3 of 5 | 56%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 8 | 57%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Lint violations | Code Quality | 25% | The component's code meets the organization's lint rules. | Fix the 5 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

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

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ style
└─ Collection.Slot
   └─ Primitive.div  role="presentation"  ·  3 styles, 3 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **style** — Rhodist could not tell what kind of element \<style> is.
- (~) **Primitive.div** — 3 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.div | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SelectViewport
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectViewport: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationMenuList: [0.82, 0.36]
    SelectLabel: [0.57, 0.35]
    PopperContent: [0.53, 0.37]
    ScrollAreaViewport: [0.51, 0.10]
    SelectSeparator: [0.47, 0.50]
    SelectItemText: [0.31, 0.35]
    ToastDescription +1 tied: [0.18, 0.23]
    NavigationMenuSub: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.18 | 1 | [SelectLabel](radix-ui-react-select-selectlabel.md) |
| 0.19 | 1 | [PopperContent](radix-ui-react-popper-poppercontent.md) |
| 0.19 | 1 | [ScrollAreaViewport](radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.19 | 1 | [SelectSeparator](radix-ui-react-select-selectseparator.md) |
| 0.20 | 1 | [SelectItemText](radix-ui-react-select-selectitemtext.md) |
| 0.21 | 2 | [ToastDescription](radix-ui-react-toast-toastdescription.md), [ToastTitle](radix-ui-react-toast-toasttitle.md) |
| 0.22 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.23 | 1 | [PopperAnchor](radix-ui-react-popper-popperanchor.md) |
| 0.25 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.25 | 1 | [SelectContent](radix-ui-react-select-selectcontent.md) |
| 0.25 | 1 | [ScrollAreaContent](radix-ui-react-scroll-area-scrollareacontent.md) |
| 0.25 | 1 | [SelectPortal](radix-ui-react-select-selectportal.md) |
| 0.25 | 3 | [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md), [NavigationMenuIndicator](radix-ui-react-navigation-menu-navigationmenuindicator.md), [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) |
| 0.26 | 1 | [SelectGroup](radix-ui-react-select-selectgroup.md) |
| 0.26 | 1 | [ToastAction](radix-ui-react-toast-toastaction.md) |
| 0.27 | 1 | [NavigationMenuItem](radix-ui-react-navigation-menu-navigationmenuitem.md) |
| 0.27 | 2 | [SelectScrollDownButton](radix-ui-react-select-selectscrolldownbutton.md), [SelectScrollUpButton](radix-ui-react-select-selectscrollupbutton.md) |
| 0.27 | 1 | [ScrollAreaThumb](radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.27 | 1 | [ProgressBarContentViewDeprecated](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.27 | 1 | [SelectValue](radix-ui-react-select-selectvalue.md) |
| 0.28 | 1 | [ScrollAreaScrollbar](radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.28 | 1 | [ToastProvider](radix-ui-react-toast-toastprovider.md) |
| 0.28 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-react-popoverbutton.md) |
| 0.28 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.28 | 1 | [SelectProvider](radix-ui-react-select-selectprovider.md) |
| 0.29 | 1 | [SparkSegmentedControlItemRenderer](../leboncoin-spark-ios/sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.30 | 1 | [ContextMenuTrigger](radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.30 | 1 | [ScrollArea](radix-ui-react-scroll-area-scrollarea.md) |
| 0.30 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](../leboncoin-spark-ios/sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](../leboncoin-spark-ios/sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.30 | 1 | [PopoverViewDeprecated](../leboncoin-spark-ios/sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.30 | 2 | [MenuLabel](radix-ui-react-menu-menulabel.md), [ProgressIndicator](radix-ui-react-progress-progressindicator.md) |
| 0.30 | 1 | [ScrollAreaCorner](radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.30 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/select/src/select.tsx`
- Read on 2026-12-02
- Fingerprint `5d2b33e22966`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
