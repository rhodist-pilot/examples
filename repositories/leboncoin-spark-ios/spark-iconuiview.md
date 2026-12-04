---
component: leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift:IconUIView
name: IconUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 53.77
dimensions:
  accessibility: 0
  api-design: 0.8
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.5714
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.5
  token-compliance: 0.1527
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - color-tokens
  - component-description
  - edge-case-coverage
  - image-name
  - input-defaults
  - null-tolerance
  - rtl-layout-awareness
  - spacing-tokens
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerUIView.swift:SpinnerUIView
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/Container/ProgressBarContainerUIView.swift:ProgressBarContainerUIView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkUISpinner.swift:SparkUISpinner
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: cbc0ded542fa
---

# IconUIView

[← all components](../../README.md) · 53.8 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title IconUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["IconUIView"]{0.000, 0.153, 0.800, 0.571, 0.500, 1.000, 1.000, 1.000, 0.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 15%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 4 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          identifier="(dynamic)"  ·  1 styles, 1 hardcoded
└─ UIImageView  3 styles, 3 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIImageView** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title IconUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SpinnerUIView: [0.82, 0.74]
    ProgressBarContainerUIView: [0.74, 0.88]
    SparkUISpinner: [0.72, 0.76]
    DragHandle: [0.32, 0.90]
    ProgressBarMainUIViewDeprecated: [0.17, 0.82]
    SparkUITag: [0.13, 0.67]
    SparkBadge: [0.11, 0.84]
    RatingDisplayUIView: [0.08, 0.82]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.15 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.15 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.20 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.22 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.22 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.23 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.23 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.23 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.23 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.23 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.23 | 1 | [CheckboxCardStates](../leboncoin-spark-android/spark-checkboxcardstates.md) |
| 0.24 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.24 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.24 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.24 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.24 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.24 | 1 | [SparkNavigationBar](../leboncoin-spark-android/spark-sparknavigationbar.md) |
| 0.25 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.25 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.25 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.25 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.25 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.25 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.26 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.26 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.26 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.26 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.26 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.26 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.26 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.26 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.26 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.26 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.26 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift`
- Read on 2026-12-04
- Fingerprint `cbc0ded542fa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
