---
component: timolins/react-hot-toast#src/components/toast-bar.tsx:ToastBar
name: ToastBar
repository: timolins/react-hot-toast
origin: installed
owner: Timo Lins
ownerSource: manifest
version: 2.3.0
score: 58.84
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.6667
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - null-tolerance
  - test-existence
  - translatable-text
  - tree-shakability
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/meter/MeterValue.tsx:Meter.Value
  - leboncoin/spark-web#packages/components/src/circular-meter/CircularMeterValue.tsx:CircularMeter.Value
  - leboncoin/spark-web#packages/components/src/progress/ProgressValue.tsx:Progress.Value
  - leboncoin/spark-web#packages/components/src/input/InputIcon.tsx:InputIcon
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxPortal.tsx:Combobox.Portal
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 439954d123b3
---

# ToastBar

[← all components](../../README.md) · 58.8 · react · timolins/react-hot-toast

**Author:** `Timo Lins` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ToastBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ToastBar"]{1.000, 0.667, 0.143, 0.000, 0.667, 1.000, 1.000, 0.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: toast, position, style, children. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ToastBarBase  text from computed
└─ Fragment   when children is not a function
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ToastBarBase | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ToastBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastBar: [0.93, 0.50] radius: 8, color: #1a7f37
    Meter.Value: [0.82, 0.86]
    CircularMeter.Value +1 tied: [0.64, 0.76]
    InputIcon: [0.54, 0.83]
    Combobox.Portal +2 tied: [0.13, 0.78]
    DirectionProvider +1 tied: [0.12, 0.72]
    MainTreeProvider: [0.10, 0.81]
    SizeContextProvider: [0.09, 0.90]
    IdProvider +2 tied: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Meter.Value](../leboncoin-spark-web/spark-ui-components-meter-value.md) |
| 0.17 | 2 | [CircularMeter.Value](../leboncoin-spark-web/spark-ui-components-circularmeter-value.md), [Progress.Value](../leboncoin-spark-web/spark-ui-components-progress-value.md) |
| 0.17 | 1 | [InputIcon](../leboncoin-spark-web/spark-ui-components-inputicon.md) |
| 0.18 | 3 | [Combobox.Portal](../leboncoin-spark-web/spark-ui-components-combobox-portal.md), [Dropdown.Portal](../leboncoin-spark-web/spark-ui-components-dropdown-portal.md), [Popover.Portal](../leboncoin-spark-web/spark-ui-components-popover-portal.md) |
| 0.18 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.18 | 1 | [MainTreeProvider](../tailwindlabs-headlessui/headlessui-react-maintreeprovider.md) |
| 0.18 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.18 | 3 | [IdProvider](../tailwindlabs-headlessui/headlessui-react-idprovider.md), [PopoverProvider](../leboncoin-spark-web/spark-ui-components-popoverprovider.md), [PrimitiveNode](../rhodist-pilot-primitives/repo-ssr-testing-primitivenode.md) |
| 0.18 | 8 | [Combobox.LeadingIcon](../leboncoin-spark-web/spark-ui-components-combobox-leadingicon.md), [ComboboxGroupProvider](../leboncoin-spark-web/spark-ui-components-comboboxgroupprovider.md), [Dropdown.LeadingIcon](../leboncoin-spark-web/spark-ui-components-dropdown-leadingicon.md), [DropdownGroupProvider](../leboncoin-spark-web/spark-ui-components-dropdowngroupprovider.md), [Select.LeadingIcon](../leboncoin-spark-web/spark-ui-components-select-leadingicon.md), [SelectGroupProvider](../leboncoin-spark-web/spark-ui-components-selectgroupprovider.md) and 2 more |
| 0.19 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.19 | 1 | [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) |
| 0.19 | 1 | [Button.Group](../ant-design-ant-design/antd-button-group.md) |
| 0.20 | 1 | [ConfirmDialogWrapper](../ant-design-ant-design/antd-confirmdialogwrapper.md) |
| 0.20 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](../leboncoin-spark-web/spark-ui-components-formfieldprovider.md), [RadioGroupProvider](../leboncoin-spark-web/spark-ui-components-radiogroupprovider.md) |
| 0.20 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.20 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.20 | 2 | [DialogProvider](../leboncoin-spark-web/spark-ui-components-dialogprovider.md), [DrawerProvider](../leboncoin-spark-web/spark-ui-components-drawerprovider.md) |
| 0.20 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.20 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.21 | 1 | [DrawerViewport](../mui-base-ui/base-ui-react-drawerviewport.md) |
| 0.21 | 2 | [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md), [RedirectErrorBoundary · next](../vercel-next-js/next-redirecterrorboundary.md) |
| 0.21 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.21 | 1 | [PressResponder](../adobe-react-spectrum/react-aria-interactions-pressresponder.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/components/toast-bar.tsx`
- Read on 2026-12-02
- Fingerprint `439954d123b3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
