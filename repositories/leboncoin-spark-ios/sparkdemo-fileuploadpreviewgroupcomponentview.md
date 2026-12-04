---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/PreviewGroup/FileUploadPreviewGroupComponentView.swift:FileUploadPreviewGroupComponentView
name: FileUploadPreviewGroupComponentView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 81.93
dimensions:
  accessibility: null
  api-design: 0.4
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - component-description
  - composed-content
  - element-access
  - input-documentation
  - style-overrides
  - typed-inputs
  - usage-examples
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/rating/RatingExamples.kt:RatingInputSample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt:LabeledCheckboxGroupExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt:LabeledRadioButtonGroupExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/rating/RatingExamples.kt:RatingFull
  - leboncoin/spark-android#spark/src/samples/kotlin/com/adevinta/spark/samples/components/ButtonSample.kt:ButtonSample
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 8190101e2f3f
---

# FileUploadPreviewGroupComponentView

[← all components](../../README.md) · 81.9 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FileUploadPreviewGroupComponentView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FileUploadPreviewGroupComponentView"]{1.000, 0.400, 0.438, 0.920, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: theme. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: theme. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
VStack                          1 styles
├─ SparkFileUploadPreviewGroup
└─ Spacer
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) | — | 79.7 |

## How it compares

```mermaid
quadrantChart
    title FileUploadPreviewGroupComponentView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FileUploadPreviewGroupComponentView: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingInputSample: [0.82, 0.10]
    LabeledCheckboxGroupExample +1 tied: [0.81, 0.18]
    RatingFull: [0.71, 0.10]
    ButtonSample +1 tied: [0.69, 0.23]
    RatingDisplaySample: [0.15, 0.19]
    CheckboxDemo +1 tied: [0.10, 0.12]
    BorderIllustrationView +2 tied: [0.08, 0.53]
    HorizontalRadioButtonCardGroupExample +3 tied: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.03 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.04 | 1 | [RatingFull](../leboncoin-spark-android/spark-catalog-ratingfull.md) |
| 0.04 | 2 | [ButtonSample](../leboncoin-spark-android/spark-buttonsample.md), [RatingsScenario](../leboncoin-spark-android/spark-catalog-ratingsscenario.md) |
| 0.12 | 1 | [RatingDisplaySample](../leboncoin-spark-android/spark-catalog-ratingdisplaysample.md) |
| 0.13 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.13 | 3 | [BorderIllustrationView](sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](sparkdemo-cornerradiusillustrationview.md) |
| 0.13 | 4 | [HorizontalRadioButtonCardGroupExample](../leboncoin-spark-android/spark-catalog-horizontalradiobuttoncardgroupexample.md), [RadioButtonCardWithoutToggleExample](../leboncoin-spark-android/spark-catalog-radiobuttoncardwithouttoggleexample.md), [SwitchCardListExample](../leboncoin-spark-android/spark-catalog-switchcardlistexample.md), [VerticalCheckboxCardGroupExample](../leboncoin-spark-android/spark-catalog-verticalcheckboxcardgroupexample.md) |
| 0.13 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.13 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.13 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.13 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.13 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.14 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.14 | 1 | [FileUploadComponentView](sparkdemo-fileuploadcomponentview.md) |
| 0.14 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.15 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.15 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.15 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.15 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.16 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.16 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.16 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.16 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.16 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.16 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.16 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.17 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.17 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.17 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Components/FileUpload/PreviewGroup/FileUploadPreviewGroupComponentView.swift`
- Read on 2026-12-04
- Fingerprint `8190101e2f3f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
