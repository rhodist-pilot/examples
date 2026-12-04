---
component: leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift:CheckboxControlUIView
name: CheckboxControlUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 66.19
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.4
  i18n: 0
  performance: 1
  resilience: null
  security: 1
  testing: 0.8
  token-compliance: 0.176
  versioning: null
findings: 8
failing:
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/Subview/SegmentedGaugeSegmentUIView.swift:SegmentedGaugeSegmentUIView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/UIKit/Subview/DividerSeparatorUIView.swift:DividerSeparatorUIView
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/UIKit/RadioButtonToggleUIView.swift:RadioButtonToggleUIView
  - AcmeKit#Sources/Badge.swift:Badge
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 5ee8e3b993f9
---

# CheckboxControlUIView

[← all components](../../README.md) · 66.2 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CheckboxControlUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["CheckboxControlUIView"]{0.176, 1.000, 0.400, 0.800, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 80% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView     isEnabled="(dynamic)"  ·  3 styles, 3 hardcoded
└─ UIView  isHidden="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CheckboxControlUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CheckboxControlUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarMainUIViewDeprecated: [0.82, 0.69]
    SegmentedGaugeSegmentUIView: [0.33, 0.56]
    DividerSeparatorUIView: [0.29, 0.77]
    RadioButtonToggleUIView: [0.27, 0.43]
    Badge: [0.16, 0.49]
    ProgressTrackerTrackUIView: [0.16, 0.44]
    FormFieldDynamicUIView: [0.14, 0.90]
    CompanyAvatarPlaceholder: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.17 | 1 | [SegmentedGaugeSegmentUIView](spark-segmentedgaugesegmentuiview.md) |
| 0.18 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.18 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.19 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.19 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.19 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.20 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.20 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.20 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.20 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.21 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.21 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.21 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.21 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.22 | 1 | [ShapeSample](../leboncoin-spark-android/spark-catalog-shapesample.md) |
| 0.22 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.22 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.22 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.22 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.22 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.23 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.23 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.23 | 3 | [BorderIllustrationView](sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](sparkdemo-cornerradiusillustrationview.md) |
| 0.23 | 1 | [LabeledSwitchGroupExample](../leboncoin-spark-android/spark-catalog-labeledswitchgroupexample.md) |
| 0.23 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.23 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.23 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.23 | 1 | [Providers](../rhodist-pilot-primitives/repo-ssr-testing-providers.md) |
| 0.23 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.23 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.23 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.24 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift`
- Read on 2026-12-04
- Fingerprint `5ee8e3b993f9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
