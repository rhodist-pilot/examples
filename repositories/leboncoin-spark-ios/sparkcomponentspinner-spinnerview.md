---
component: leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift:SpinnerView
name: SpinnerView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 81.21
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - element-access
  - input-documentation
  - style-overrides
  - usage-examples
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkSpinner.swift:SparkSpinner
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/Deprecated/TagView.swift:TagView
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconView.swift:IconView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemRenderer.swift:SparkTabItemRenderer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarAddonScope.kt:OnlineIndicator
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: f295f4baeca9
---

# SpinnerView

[← all components](../../README.md) · 81.2 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SpinnerView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SpinnerView"]{1.000, 0.800, 0.500, 0.440, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 50%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent, spinnerSize, theme. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Circle  accessibilityIdentifier="(dynamic)"  ·  5 styles
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SpinnerView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SpinnerView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSpinner: [0.82, 0.63]
    TagView: [0.26, 0.50]
    IconView: [0.22, 0.42]
    SparkTabItemRenderer: [0.19, 0.81]
    OnlineIndicator: [0.19, 0.32]
    WaSkeleton: [0.11, 0.10]
    BadgeView: [0.08, 0.58]
    CardHeading: [0.08, 0.23]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.23 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.24 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.24 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.24 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.26 | 1 | [WaSkeleton](../shoelace-style-webawesome/awesome-me-webawesome-waskeleton.md) |
| 0.26 | 1 | [BadgeView](sparkcomponentbadge-badgeview.md) |
| 0.26 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.26 | 1 | [TabBackgroundLineDeprecated](sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.27 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.27 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.28 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.28 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.28 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.28 | 3 | [CssVariableValue](../leboncoin-spark-web/spark-cssvariablevalue.md), [CssVariableValueFirst](../leboncoin-spark-web/spark-cssvariablevaluefirst.md), [SpacingValue](../leboncoin-spark-web/spark-spacingvalue.md) |
| 0.28 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.29 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.29 | 3 | [BorderIllustrationView](sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](sparkdemo-cornerradiusillustrationview.md) |
| 0.29 | 1 | [SparkBadge](sparkcomponentbadge-sparkbadge.md) |
| 0.29 | 1 | [ConfiguredBottomSheet](../leboncoin-spark-android/spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-configuredbottomsheet.md) |
| 0.29 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.29 | 1 | [LayoutSpacingItemView](sparkdemo-layoutspacingitemview.md) |
| 0.30 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.30 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.30 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.30 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.30 | 1 | [ProgressTrackerIndicatorView](sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.30 | 1 | [DimItemView](sparkdemo-dimitemview.md) |
| 0.30 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.30 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.30 | 1 | [BorderItemView](sparkdemo-borderitemview.md) |
| 0.30 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.30 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.30 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.30 | 1 | [ComputedValue](../leboncoin-spark-web/spark-computedvalue.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift`
- Read on 2026-12-04
- Fingerprint `f295f4baeca9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
