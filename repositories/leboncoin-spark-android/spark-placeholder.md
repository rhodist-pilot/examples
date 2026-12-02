---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:PlaceHolder
name: PlaceHolder
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 76.74
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 0.6792
  composition: 0.375
  dependencies: 1
  documentation: 0.375
  i18n: 0.6667
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - simple-functions
  - small-files
  - style-overrides
  - text-overflow-handling
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/InputOTP/Sources/Core/View/Internal/InputOTPSlot.swift:InputOTPSlot
  - huntabyte/bits-ui#docs/src/lib/components/icons/switch-off.svelte:SwitchOff
  - huntabyte/bits-ui#docs/src/lib/components/icons/switch-on.svelte:SwitchOn
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo.svelte:SliderDemo
  - huntabyte/bits-ui#docs/src/lib/components/demos/slider-demo-vertical.svelte:SliderDemoVertical
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 47aebea61222
---

# PlaceHolder

[← all components](../../README.md) · 76.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title PlaceHolder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PlaceHolder"]{1.000, 0.750, 0.375, 0.860, 0.333, 0.679, 1.000, 0.667, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 68%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1777 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box      when text is provided
└─ Text  text from prop
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkTextField](spark-sparktextfield.md) | 75.4 |

## How it compares

```mermaid
quadrantChart
    title PlaceHolder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PlaceHolder: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTPSlot: [0.82, 0.43]
    SwitchOff +1 tied: [0.80, 0.18]
    SliderDemo +1 tied: [0.56, 0.15]
    Colors: [0.55, 0.18]
    DotsIndicatorDot: [0.48, 0.51]
    MeterDemo: [0.48, 0.11]
    ProgressDemo: [0.21, 0.10]
    CustomPortalContainer: [0.08, 0.11]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.18 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.19 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |
| 0.19 | 1 | [Colors](spark-core-colors.md) |
| 0.20 | 1 | [DotsIndicatorDot](../leboncoin-spark-ios/sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.20 | 1 | [MeterDemo](../huntabyte-bits-ui/docs-meterdemo.md) |
| 0.21 | 1 | [ProgressDemo](../huntabyte-bits-ui/docs-progressdemo.md) |
| 0.21 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.22 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.22 | 1 | [EnergyRatingExample](spark-catalog-energyratingexample.md) |
| 0.22 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |
| 0.22 | 1 | [FilterExample](spark-catalog-filterexample.md) |
| 0.22 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.23 | 1 | [MultiRowExample](spark-catalog-multirowexample.md) |
| 0.23 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.23 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |
| 0.23 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.23 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.23 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.23 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.23 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.23 | 1 | [SingleRowExample](spark-catalog-singlerowexample.md) |
| 0.23 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.23 | 1 | [SupportingText](spark-supportingtext.md) |
| 0.23 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.24 | 1 | [RatingSimpleSample](spark-catalog-ratingsimplesample.md) |
| 0.24 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.24 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.24 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.24 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.24 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.24 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt`
- Read on 2026-12-02
- Fingerprint `47aebea61222`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
