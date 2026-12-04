---
component: leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/Deprecated/SwiftUI/SnackbarView.swift:SnackbarView
name: SnackbarView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.77
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.3846
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-naming
  - interaction-tests
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkView.swift:TextLinkView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/SwiftUI/Internal/SparkTabItemRenderer.swift:SparkTabItemRenderer
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/Deprecated/TagView.swift:TagView
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/View/SwiftUI/SparkCard.swift:SparkCard
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 4d960214ecbc
---

# SnackbarView

[← all components](../../README.md) · 73.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SnackbarView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SnackbarView"]{1.000, 0.500, 0.571, 0.385, 1.000, 1.000, 1.000, 1.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 3 of 3 | 100% |
| API Design | 0.10 | 70% | 2 of 6 | 50%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 38%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: action (event), image (slot). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ZStack      accessibilityElement="contain"  ·  accessibilityIdentifier="(dynamic)"  ·  1 styles
├─ self
└─ VStack   2 styles
   └─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SnackbarView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SnackbarView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextLinkView: [0.82, 0.53]
    SparkTabItemRenderer: [0.68, 0.90]
    TagView: [0.52, 0.70]
    SparkCard: [0.38, 0.66]
    ConfigurationItemView +1 tied: [0.25, 0.83]
    Tag: [0.21, 0.58]
    SparkDivider: [0.16, 0.71]
    ComponentDisplayView: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.34 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.35 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.36 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.37 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.37 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.37 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.38 | 1 | [ComponentDisplayView](sparkdemo-componentdisplayview.md) |
| 0.38 | 1 | [ChipView](sparkcomponentchip-chipview.md) |
| 0.38 | 1 | [PopoverViewDeprecated](sparkcomponentpopover-popoverviewdeprecated.md) |
| 0.38 | 1 | [SparkSegmentedControlItemRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemrenderer.md) |
| 0.38 | 2 | [SparkSegmentedControlItemAccessibilityRenderer](sparkcomponentsegmentedcontrol-sparksegmentedcontrolitemaccessibilityrenderer.md), [SparkTabItemAccessibilityRenderer](sparkcomponenttab-sparktabitemaccessibilityrenderer.md) |
| 0.39 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.39 | 4 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md), [SparkLazyVStack](sparkcommon-sparklazyvstack.md), [SparkVStack](sparkcommon-sparkvstack.md) |
| 0.39 | 1 | [Skeleton.Avatar](../ant-design-ant-design/antd-skeleton-avatar.md) |
| 0.39 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.39 | 1 | [ButtonView](sparkcomponentbutton-buttonview.md) |
| 0.39 | 1 | [TextFieldAddons](sparkcomponenttextinput-textfieldaddons.md) |
| 0.39 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.39 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.39 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.39 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.39 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.39 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.40 | 1 | [SparkTextLink](sparkcomponenttextlink-sparktextlink.md) |
| 0.40 | 1 | [FileUploadPreviewGroupComponentView](sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.40 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.40 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.40 | 1 | [RatingInputSample](../leboncoin-spark-android/spark-catalog-ratinginputsample.md) |
| 0.40 | 1 | [RatingFull](../leboncoin-spark-android/spark-catalog-ratingfull.md) |
| 0.40 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.40 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.40 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Snackbar/Sources/Core/View/Deprecated/SwiftUI/SnackbarView.swift`
- Read on 2026-12-04
- Fingerprint `4d960214ecbc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
