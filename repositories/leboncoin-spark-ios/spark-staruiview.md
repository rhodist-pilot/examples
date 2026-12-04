---
component: leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/StarUIView.swift:StarUIView
name: StarUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 74.29
dimensions:
  accessibility: null
  api-design: 0.9436
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7338
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.92
  token-compliance: 0.184
  versioning: 1
findings: 6
failing:
  - border-tokens
  - color-tokens
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/UIKit/AdaptiveUIStackView.swift:SparkAdaptiveUIStackView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Cell
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Indicator
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeUIView.swift:BadgeUIView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift:SpinnerUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 5150f5f475ee
---

# StarUIView

[← all components](../../README.md) · 74.3 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title StarUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["StarUIView"]{0.184, 0.944, 0.734, 0.920, 1.000, 1.000, 1.000, 0.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 94% |
| Documentation | 0.10 | 70% | 5 of 6 | 73% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView      2 styles, 2 hardcoded
├─ UIColor
└─ UIColor
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title StarUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    StarUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAdaptiveUIStackView: [0.82, 0.69]
    Cell: [0.71, 0.58]
    Indicator · spark: [0.40, 0.48]
    BadgeUIView: [0.39, 0.26]
    SpinnerUIView: [0.36, 0.41]
    IconUIView: [0.10, 0.10]
    RadioButtonToggleUIView: [0.09, 0.28]
    TabBackgroundLineDeprecated: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [SparkAdaptiveUIStackView](spark-sparkadaptiveuistackview.md) |
| 0.25 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.26 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) |
| 0.26 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.27 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.28 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.28 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.28 | 1 | [TabBackgroundLineDeprecated](sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.28 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.29 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.29 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.30 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.30 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.30 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.30 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.30 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.30 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.31 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.31 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.31 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.31 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.31 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.31 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.31 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.32 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.32 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.32 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.32 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.32 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.32 | 1 | [RawOptionList](../react-component-cascader/rc-component-cascader-rawoptionlist.md) |
| 0.32 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.32 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.32 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.32 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.32 | 1 | [SparkCard](../leboncoin-spark-android/spark-sparkcard.md) |
| 0.32 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.32 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/StarUIView.swift`
- Read on 2026-12-04
- Fingerprint `5150f5f475ee`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
