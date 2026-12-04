---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabBackgroundLineDeprecated.swift:TabBackgroundLineDeprecated
name: TabBackgroundLineDeprecated
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 82.72
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarAddonScope.kt:OnlineIndicator
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerTrackUIView.swift:ProgressTrackerTrackUIView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:CardHeading
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Color/ColorItemView.swift:ColorItemShape
  - radix-ui/primitives#packages/react/aspect-ratio/src/aspect-ratio.tsx:AspectRatio
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: ef0df1dad1e4
---

# TabBackgroundLineDeprecated

[← all components](../../README.md) · 82.7 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabBackgroundLineDeprecated
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["TabBackgroundLineDeprecated"]{1.000, 0.750, 0.286, 0.880, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 3 of 3 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: color, lineHeight, width. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Rectangle  4 styles
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TabApportionsSizeViewDeprecated](sparkcomponenttab-tabapportionssizeviewdeprecated.md) | 80.9 |
| [TabEqualSizeViewDeprecated](sparkcomponenttab-tabequalsizeviewdeprecated.md) | 80.9 |

## How it compares

```mermaid
quadrantChart
    title TabBackgroundLineDeprecated
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabBackgroundLineDeprecated: [0.93, 0.50] radius: 8, color: #1a7f37
    OnlineIndicator: [0.82, 0.39]
    ProgressTrackerTrackUIView: [0.67, 0.14]
    CardHeading: [0.31, 0.35]
    ColorItemShape: [0.20, 0.51]
    AspectRatio: [0.20, 0.46]
    CompanyAvatarPlaceholder: [0.17, 0.44]
    BorderIllustrationView +2 tied: [0.09, 0.52]
    LabeledSwitchGroupExample: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.19 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.21 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.22 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.22 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.22 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.22 | 3 | [BorderIllustrationView](sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](sparkdemo-cornerradiusillustrationview.md) |
| 0.22 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.23 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.23 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.23 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.23 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.23 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.23 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.23 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.23 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.23 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.24 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.24 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.24 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.24 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.24 | 1 | [Steps](../ant-design-ant-design/antd-components-progress-steps-steps.md) |
| 0.25 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.25 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.25 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.25 | 1 | [SingleExampleShowcase](../leboncoin-spark-android/catalog-singleexampleshowcase.md) |
| 0.25 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.25 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.25 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.25 | 3 | [CssVariableValue](../leboncoin-spark-web/spark-cssvariablevalue.md), [CssVariableValueFirst](../leboncoin-spark-web/spark-cssvariablevaluefirst.md), [SpacingValue](../leboncoin-spark-web/spark-spacingvalue.md) |
| 0.25 | 2 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabBackgroundLineDeprecated.swift`
- Read on 2026-12-04
- Fingerprint `ef0df1dad1e4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
