---
component: radix-ui/primitives#packages/react/toast/src/toast.tsx:ToastDescription
name: ToastDescription
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 1.3.1
score: 64.05
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.727
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.7575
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
  - radix-ui/primitives#packages/react/toast/src/toast.tsx:ToastTitle
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectLabel
  - radix-ui/primitives#packages/react/popper/src/popper.tsx:PopperAnchor
  - radix-ui/primitives#packages/react/select/src/select.tsx:SelectSeparator
  - radix-ui/primitives#packages/react/navigation-menu/src/navigation-menu.tsx:NavigationMenuList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c893bfacbeef
---

# ToastDescription

[← all components](../../README.md) · 64.0 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ToastDescription
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastDescription"]{1.000, 0.800, 0.071, 0.400, 0.757, 0.727, 1.000, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 4 of 5 | 76% |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 12 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeToast. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Primitive.div
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Primitive.div | `@radix-ui/react-primitive` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ToastTitle](radix-ui-react-toast-toasttitle.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ToastDescription
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastDescription +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectLabel: [0.82, 0.68]
    PopperAnchor: [0.60, 0.74]
    SelectSeparator: [0.60, 0.90]
    NavigationMenuList: [0.56, 0.70]
    SelectItemText: [0.24, 0.68]
    PopperContent: [0.23, 0.72]
    MenuLabel +1 tied: [0.15, 0.61]
    ScrollAreaViewport: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ToastTitle](radix-ui-react-toast-toasttitle.md) |
| 0.11 | 1 | [SelectLabel](radix-ui-react-select-selectlabel.md) |
| 0.13 | 1 | [PopperAnchor](radix-ui-react-popper-popperanchor.md) |
| 0.13 | 1 | [SelectSeparator](radix-ui-react-select-selectseparator.md) |
| 0.14 | 1 | [NavigationMenuList](radix-ui-react-navigation-menu-navigationmenulist.md) |
| 0.17 | 1 | [SelectItemText](radix-ui-react-select-selectitemtext.md) |
| 0.18 | 1 | [PopperContent](radix-ui-react-popper-poppercontent.md) |
| 0.18 | 2 | [MenuLabel](radix-ui-react-menu-menulabel.md), [ProgressIndicator](radix-ui-react-progress-progressindicator.md) |
| 0.19 | 1 | [ScrollAreaViewport](radix-ui-react-scroll-area-scrollareaviewport.md) |
| 0.19 | 1 | [NavigationMenuSub](radix-ui-react-navigation-menu-navigationmenusub.md) |
| 0.21 | 1 | [ToastAction](radix-ui-react-toast-toastaction.md) |
| 0.21 | 3 | [NavigationMenuContent](radix-ui-react-navigation-menu-navigationmenucontent.md), [NavigationMenuIndicator](radix-ui-react-navigation-menu-navigationmenuindicator.md), [NavigationMenuViewport](radix-ui-react-navigation-menu-navigationmenuviewport.md) |
| 0.21 | 1 | [SelectViewport](radix-ui-react-select-selectviewport.md) |
| 0.22 | 1 | [Portal](radix-ui-react-portal-portal.md) |
| 0.23 | 1 | [Separator](radix-ui-react-separator-separator.md) |
| 0.23 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.23 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.23 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.23 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.23 | 1 | [ProgressBarContentViewDeprecated](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.23 | 1 | [AspectRatio](radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.23 | 1 | [SelectArrow](radix-ui-react-select-selectarrow.md) |
| 0.23 | 1 | [SelectContent](radix-ui-react-select-selectcontent.md) |
| 0.23 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.23 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.24 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-react-popoverbutton.md) |
| 0.24 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.24 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.24 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.24 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.24 | 1 | [SelectPortal](radix-ui-react-select-selectportal.md) |
| 0.25 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.25 | 1 | [TabsContent](radix-ui-react-tabs-tabscontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/toast/src/toast.tsx`
- Read on 2026-12-02
- Fingerprint `c893bfacbeef`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
