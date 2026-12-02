---
component: ant-design/ant-design#components/config-provider/MotionWrapper.tsx:MotionWrapper
name: MotionWrapper
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 76.28
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.1429
  i18n: 1
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - null-tolerance
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - adobe/react-spectrum#src/PressResponder.tsx:ClearPressResponder
  - leboncoin/spark-web#packages/components/src/form-field/FormFieldProvider.tsx:FormFieldProvider
  - leboncoin/spark-web#packages/components/src/radio-group/RadioGroupProvider.tsx:RadioGroupProvider
  - ant-design/ant-design#components/config-provider/SizeContext.tsx:SizeContextProvider
  - ant-design/ant-design#components/config-provider/DisabledContext.tsx:DisabledContextProvider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4dae928e0164
---

# MotionWrapper

[← all components](../../README.md) · 76.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MotionWrapper
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MotionWrapper"]{1.000, 0.800, 0.143, 0.880, 0.500, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
MotionCacheContext.Provider
└─ MotionProvider            text from prop
   └─ children               text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MotionCacheContext.Provider | — | _not audited_ |
| MotionProvider | `@rc-component/motion` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title MotionWrapper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MotionWrapper: [0.93, 0.50] radius: 8, color: #1a7f37
    ClearPressResponder +2 tied: [0.82, 0.53]
    SizeContextProvider: [0.64, 0.61]
    DisabledContextProvider: [0.63, 0.61]
    DirectionProvider +1 tied: [0.62, 0.28]
    LocaleProvider: [0.30, 0.34]
    Combobox.LeadingIcon +7 tied: [0.16, 0.31]
    IdProvider +2 tied: [0.10, 0.10]
    MainTreeProvider: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.05 | 1 | [SizeContextProvider](antd-sizecontextprovider.md) |
| 0.05 | 1 | [DisabledContextProvider](antd-disabledcontextprovider.md) |
| 0.05 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.08 | 1 | [LocaleProvider](antd-localeprovider.md) |
| 0.09 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.10 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.10 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.11 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.12 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.14 | 2 | [OpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-openclosedprovider.md), [ResetOpenClosedProvider](../tailwindlabs-headlessui/headlessui-react-resetopenclosedprovider.md) |
| 0.14 | 1 | [FocusableProvider](../adobe-react-spectrum/react-aria-interactions-focusableprovider.md) |
| 0.14 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |
| 0.14 | 1 | [ToastProvider](../leboncoin-spark-web/spark-ui-components-toastprovider.md) |
| 0.15 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.15 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.15 | 1 | [Menu.SubMenu](antd-menu-submenu.md) |
| 0.15 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](../leboncoin-spark-web/spark-ui-components-ratingdisplayprovider.md) |
| 0.16 | 2 | [CloseProvider](../tailwindlabs-headlessui/headlessui-react-closeprovider.md), [DisabledProvider](../tailwindlabs-headlessui/headlessui-react-disabledprovider.md) |
| 0.16 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.16 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.16 | 1 | [Menu.Item](antd-menu-item.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/config-provider/MotionWrapper.tsx`
- Read on 2026-12-02
- Fingerprint `4dae928e0164`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
