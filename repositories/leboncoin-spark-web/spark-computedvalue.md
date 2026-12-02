---
component: leboncoin/spark-web#documentation/helpers/TokenPreview/index.tsx:ComputedValue
name: ComputedValue
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 46.05
dimensions:
  accessibility: null
  api-design: 0.25
  code-quality: 0.9749
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.0714
  i18n: 0
  performance: 0.8931
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - license-compatibility
  - locale-aware-formatting
  - required-input-defaults
  - ssr-compatibility
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#documentation/helpers/TokenPreview/index.tsx:RelativeLineHeight
  - leboncoin/spark-web#documentation/helpers/TokenPreview/index.tsx:CssVariableValue
  - leboncoin/spark-web#documentation/helpers/TokenPreview/index.tsx:CssVariableValueFirst
  - leboncoin/spark-web#documentation/helpers/TokenPreview/index.tsx:SpacingValue
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/Border/Illustration/BorderIllustrationView.swift:BorderIllustrationView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: aea9eb0d570c
---

# ComputedValue

[← all components](../../README.md) · 46.0 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComputedValue
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ComputedValue"]{1.000, 0.250, 0.071, 0.000, 0.893, 0.975, 0.297, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 3 | 25%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 | 89% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: cssProperty, className. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'cssProperty', 'className', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: cssProperty, className. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ComputedValue
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComputedValue: [0.93, 0.50] radius: 8, color: #1a7f37
    RelativeLineHeight: [0.82, 0.50]
    CssVariableValue +2 tied: [0.42, 0.48]
    BorderIllustrationView +2 tied: [0.14, 0.90]
    LabeledSwitchGroupExample: [0.14, 0.68]
    ColorItemShape: [0.14, 0.89]
    InputOTP.Separator: [0.13, 0.86]
    CheckboxDemo +1 tied: [0.11, 0.62]
    DropdownRenderOption: [0.08, 0.63]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.02 | 1 | [RelativeLineHeight](spark-relativelineheight.md) |
| 0.10 | 3 | [CssVariableValue](spark-cssvariablevalue.md), [CssVariableValueFirst](spark-cssvariablevaluefirst.md), [SpacingValue](spark-spacingvalue.md) |
| 0.16 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.16 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.16 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.16 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.17 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.17 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.18 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.18 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.18 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.18 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.18 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.18 | 1 | [InputOTP.Group](spark-ui-components-inputotp-group.md) |
| 0.18 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.18 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.18 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.18 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.18 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.19 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.19 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.19 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.19 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.19 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.19 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.19 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.19 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.19 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.20 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.20 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.20 | 2 | [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpacklayout.md), [SandpackLayout · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpacklayout.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/helpers/TokenPreview/index.tsx`
- Read on 2026-12-02
- Fingerprint `aea9eb0d570c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
