---
component: leboncoin/spark-web#packages/components/src/dropdown/DropdownItemsGroupContext.tsx:DropdownGroupProvider
name: DropdownGroupProvider
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 70.32
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 1
  composition: 0.625
  dependencies: 0.6354
  documentation: 0.5625
  i18n: 1
  performance: 0.3656
  resilience: 0
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - peer-dependency-correctness
  - required-input-defaults
  - small-bundle
  - small-dependency-tree
  - style-overrides
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxLeadingIcon.tsx:Combobox.LeadingIcon
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxItemsGroupContext.tsx:ComboboxGroupProvider
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownLeadingIcon.tsx:Dropdown.LeadingIcon
  - leboncoin/spark-web#packages/components/src/select/SelectLeadingIcon.tsx:Select.LeadingIcon
  - leboncoin/spark-web#packages/components/src/select/SelectItemsGroupContext.tsx:SelectGroupProvider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9d8c89450935
---

# DropdownGroupProvider

[← all components](../../README.md) · 70.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DropdownGroupProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["DropdownGroupProvider"]{1.000, 0.400, 0.563, 0.700, 0.366, 1.000, 0.635, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 37%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'children', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 52693 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
DropdownGroupContext  text from prop
└─ children           text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DropdownGroupContext | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dropdown.Group](spark-ui-components-dropdown-group.md) | 76.6 |

## Measures the same as

Rhodist measured this component as identical to at least 6 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md) | identical |
| [ComboboxGroupProvider](spark-ui-components-comboboxgroupprovider.md) | identical |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | identical |
| [Select.LeadingIcon](spark-ui-components-select-leadingicon.md) | identical |
| [SelectGroupProvider](spark-ui-components-selectgroupprovider.md) | identical |
| [StableCollection](../tailwindlabs-headlessui/headlessui-react-stablecollection.md) | identical |

## How it compares

```mermaid
quadrantChart
    title DropdownGroupProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DropdownGroupProvider +7 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    IdProvider +2 tied: [0.82, 0.22]
    MainTreeProvider: [0.76, 0.66]
    ClearPressResponder +2 tied: [0.29, 0.80]
    MotionWrapper: [0.23, 0.76]
    DirectionProvider +1 tied: [0.22, 0.46]
    SizeContextProvider: [0.21, 0.90]
    DisabledContextProvider: [0.21, 0.90]
    Combobox.Portal +2 tied: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 7 | [Combobox.LeadingIcon](spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md), [Select.LeadingIcon](spark-ui-components-select-leadingicon.md), [SelectGroupProvider](spark-ui-components-selectgroupprovider.md), [StableCollection](../tailwindlabs-headlessui/headlessui-react-stablecollection.md) and 1 more |
| 0.02 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.03 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.09 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.09 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.10 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.10 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.10 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.11 | 3 | [Combobox.Portal](spark-ui-components-combobox-portal.md), [Dropdown.Portal](spark-ui-components-dropdown-portal.md), [Popover.Portal](spark-ui-components-popover-portal.md) |
| 0.11 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.11 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.12 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.12 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](spark-ui-components-ratingdisplayprovider.md) |
| 0.13 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.13 | 2 | [ComboboxItemProvider](spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](spark-ui-components-dropdownitemprovider.md) |
| 0.13 | 2 | [DialogProvider](spark-ui-components-dialogprovider.md), [DrawerProvider](spark-ui-components-drawerprovider.md) |
| 0.13 | 2 | [CircularMeter.Value](spark-ui-components-circularmeter-value.md), [Progress.Value](spark-ui-components-progress-value.md) |
| 0.13 | 1 | [Meter.Value](spark-ui-components-meter-value.md) |
| 0.13 | 1 | [InputIcon](spark-ui-components-inputicon.md) |
| 0.15 | 1 | [Menu.Submenu](spark-ui-components-menu-submenu.md) |
| 0.15 | 1 | [Item](../framer-motion/framer-motion-item.md) |
| 0.15 | 1 | [RedirectErrorBoundary](../vercel-next-js/next-redirecterrorboundary.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/dropdown/DropdownItemsGroupContext.tsx`
- Read on 2026-12-02
- Fingerprint `9d8c89450935`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
