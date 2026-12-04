---
component: leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkUISpinner.swift:SparkUISpinner
name: SparkUISpinner
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 70.93
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9667
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.44
  token-compliance: 0.24
  versioning: 1
findings: 7
failing:
  - accessibility-tests
  - color-tokens
  - edge-case-coverage
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/Container/ProgressBarContainerUIView.swift:ProgressBarContainerUIView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift:SpinnerUIView
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift:IconUIView
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroupDefaults.kt:Indicator
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 2987402748ab
---

# SparkUISpinner

[← all components](../../README.md) · 70.9 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUISpinner
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUISpinner"]{0.240, 1.000, 0.786, 0.440, 1.000, 0.967, 1.000, 0.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 97% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView  identifier="(dynamic)"  ·  accessibilityElement="false"  ·  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUISpinner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUISpinner: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarContainerUIView: [0.82, 0.69]
    SpinnerUIView: [0.71, 0.47]
    IconUIView: [0.33, 0.10]
    ProgressBarMainUIViewDeprecated: [0.28, 0.59]
    Indicator · spark +1 tied: [0.13, 0.68]
    DividerSeparatorUIView: [0.12, 0.67]
    CheckboxControlUIView: [0.11, 0.39]
    RadioButtonToggleUIView: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.04 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.06 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.15 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.16 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.19 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.20 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.20 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.21 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.21 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.21 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.22 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.22 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.22 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.22 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.22 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.22 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.22 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.22 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.22 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.22 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.23 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.23 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.23 | 3 | [TagFilled](../leboncoin-spark-android/spark-tagfilled.md), [TagOutlined](../leboncoin-spark-android/spark-tagoutlined.md), [TagTinted](../leboncoin-spark-android/spark-tagtinted.md) |
| 0.23 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.23 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.23 | 2 | [SegmentedGauge](../leboncoin-spark-android/spark-segmentedgauge.md), [SegmentedGaugeShort](../leboncoin-spark-android/spark-segmentedgaugeshort.md) |
| 0.23 | 1 | [TabsIndicator](../mui-base-ui/base-ui-react-tabsindicator.md) |
| 0.23 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.23 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.23 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.23 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.23 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Spinner/Sources/Core/View/SparkUISpinner.swift`
- Read on 2026-12-04
- Fingerprint `2987402748ab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
