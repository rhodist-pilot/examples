---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/hooks/use-root-containers.tsx:MainTreeProvider
name: MainTreeProvider
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 74.12
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 0.9368
  composition: 0.25
  dependencies: 1
  documentation: 0.2857
  i18n: 1
  performance: 0.956
  resilience: 0.5
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - edge-case-coverage
  - element-access
  - input-documentation
  - simple-functions
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/internal/id.tsx:IdProvider
  - leboncoin/spark-web#packages/components/src/popover/PopoverContext.tsx:PopoverProvider
  - rhodist-pilot/primitives#apps/ssr-testing/app/primitive-merge/primitive-node.tsx:PrimitiveNode
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxLeadingIcon.tsx:Combobox.LeadingIcon
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItemsGroupContext.tsx:ComboboxGroupProvider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1145f00e136e
---

# MainTreeProvider

[← all components](../../README.md) · 74.1 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MainTreeProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MainTreeProvider"]{1.000, 0.400, 0.286, 0.740, 0.956, 0.937, 1.000, 1.000, 0.500, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 5 of 5 | 96% |
| Code Quality | 0.08 | 70% | 7 of 8 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, node. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children, node. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
MainTreeContext.Provider  text from prop
├─ children               text from prop  ·  slot: default
└─ Hidden                 when resolvedMainTreeNode is not provided
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Hidden](headlessui-vue-hidden.md) | `../internal/hidden` | 70.2 |
| MainTreeContext.Provider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Popover](headlessui-react-popover.md) | 70.4 |
| [PopoverGroup](headlessui-react-popovergroup.md) | 72.5 |
| [Dialog](headlessui-react-dialog.md) | 73.4 |

## How it compares

```mermaid
quadrantChart
    title MainTreeProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MainTreeProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    IdProvider +2 tied: [0.82, 0.28]
    Combobox.LeadingIcon +7 tied: [0.74, 0.42]
    ClearPressResponder +2 tied: [0.24, 0.57]
    DirectionProvider +1 tied: [0.19, 0.40]
    MotionWrapper: [0.18, 0.55]
    SizeContextProvider: [0.17, 0.62]
    DisabledContextProvider: [0.16, 0.62]
    RootLayout: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 3 | [IdProvider](headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.03 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.09 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.10 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.10 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.10 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.10 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.11 | 1 | [RootLayout](playground-react-rootlayout.md) |
| 0.12 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.12 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.12 | 2 | [CloseProvider](headlessui-react-closeprovider.md), [DisabledProvider](headlessui-react-disabledprovider.md) |
| 0.13 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.13 | 2 | [DialogProvider](../leboncoin-spark-web/spark-ui-components-dialogprovider.md), [DrawerProvider](../leboncoin-spark-web/spark-ui-components-drawerprovider.md) |
| 0.13 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.13 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.13 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.13 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.14 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.14 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.15 | 1 | [AlertDialogProvider](../leboncoin-spark-web/spark-ui-components-alertdialogprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/hooks/use-root-containers.tsx`
- Read on 2026-12-02
- Fingerprint `1145f00e136e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
