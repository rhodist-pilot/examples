---
component: leboncoin/spark-web#packages/components/src/input-otp/InputOTPSlot.tsx:InputOTP.Slot
name: InputOTP.Slot
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 76.57
dimensions:
  accessibility: 1
  api-design: 0.6
  code-quality: 0.9842
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 0
  performance: 0.7385
  resilience: 0
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-defaults
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/data-attrs/data-attrs-value-content.svelte:DataAttrsValueContent
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/props/props-type-content.svelte:PropsTypeContent
  - huntabyte/bits-ui#docs/src/lib/components/demos/meter-demo.svelte:MeterDemo
  - leboncoin/spark-ios#Modules/Components/InputOTP/Sources/Core/View/Internal/InputOTPSlot.swift:InputOTPSlot
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo.svelte:SliderDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 673ba4888fa9
---

# InputOTP.Slot

[← all components](../../README.md) · 76.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title InputOTP.Slot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["InputOTP.Slot"]{1.000, 1.000, 0.600, 0.813, 0.740, 0.739, 0.984, 0.635, 0.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 74% |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div         text from computed
├─ span     text from computed
└─ span     when hasFakeCaret is true  ·  aria-hidden="true"
   └─ span
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yInputOTP](spark-a11yinputotp.md) | 59.8 |

## How it compares

```mermaid
quadrantChart
    title InputOTP.Slot
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InputOTP.Slot: [0.93, 0.50] radius: 8, color: #1a7f37
    DataAttrsValueContent +1 tied: [0.82, 0.26]
    MeterDemo: [0.50, 0.11]
    InputOTPSlot: [0.41, 0.43]
    SliderDemo +1 tied: [0.31, 0.15]
    SwitchOff +1 tied: [0.30, 0.18]
    NzCronExpressionLabel: [0.20, 0.53]
    ProgressDemo: [0.19, 0.10]
    Wave: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 2 | [DataAttrsValueContent](../huntabyte-bits-ui/docs-dataattrsvaluecontent.md), [PropsTypeContent](../huntabyte-bits-ui/docs-propstypecontent.md) |
| 0.20 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.20 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.20 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.20 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.21 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.21 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.21 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.21 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.21 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.21 | 1 | [InputOTP.Separator](spark-ui-components-inputotp-separator.md) |
| 0.22 | 1 | [InputOTP.Group](spark-ui-components-inputotp-group.md) |
| 0.22 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.22 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.22 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.22 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |
| 0.22 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.22 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.23 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.23 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.23 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.23 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.23 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.23 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.23 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.23 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.23 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.24 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.24 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.24 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.24 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.24 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.24 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.24 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.24 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.24 | 1 | [SimpleTabs](../tailwindlabs-headlessui/playground-vue-simpletabs.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/input-otp/InputOTPSlot.tsx`
- Read on 2026-12-02
- Fingerprint `673ba4888fa9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
