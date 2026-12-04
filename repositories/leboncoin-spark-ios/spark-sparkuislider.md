---
component: leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift:SparkUISlider
name: SparkUISlider
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.15
dimensions:
  accessibility: 1
  api-design: 0.5185
  code-quality: 0.9592
  composition: 1
  dependencies: 1
  documentation: 0.7619
  i18n: 1
  performance: 1
  resilience: 0.3333
  security: 1
  testing: 0.4154
  token-compliance: 0.2514
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - edge-case-coverage
  - few-inputs
  - input-defaults
  - interaction-tests
  - null-tolerance
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkUITextLink.swift:SparkUITextLink
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/RadioButton/View/UIKit/SparkUIRadioButton.swift:SparkUIRadioButton
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift:SparkUIChip
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/Checkbox/View/UIKit/SparkUICheckbox.swift:SparkUICheckbox
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift:TextLinkUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: eba9742ac2a1
---

# SparkUISlider

[← all components](../../README.md) · 73.2 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUISlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUISlider"]{1.000, 0.251, 0.518, 0.762, 0.415, 1.000, 0.959, 1.000, 1.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 2 of 5 | 52%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 76% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 96% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isContinuous / isFloatingValueLabel / isEnabled. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 24 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 11% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 12 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What it renders

8 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl       identifier="(dynamic)"  ·  accessibilityElement="true"  ·  isHidden="(dynamic)"  ·  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UILabel
├─ UILabel
├─ UILabel
├─ UIStackView  isHidden="(dynamic)"  ·  1 styles, 1 hardcoded
├─ UILabel
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIControl** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUISlider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUISlider: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITextLink: [0.82, 0.62]
    SparkUIRadioButton: [0.73, 0.90]
    SparkUIChip: [0.66, 0.48]
    SparkUICheckbox: [0.63, 0.75]
    TextLinkUIView: [0.33, 0.47]
    CheckboxUIView: [0.24, 0.39]
    SparkUISwitch: [0.14, 0.59]
    SparkUIButton: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.21 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.22 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.22 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.25 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.26 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.27 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.27 | 1 | [SparkUIButton](spark-sparkuibutton.md) |
| 0.31 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX · Spark](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.31 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.31 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.32 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.33 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.33 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.34 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.34 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.34 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.35 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX · Spark](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.35 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.37 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.37 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.37 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.38 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.39 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.39 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.39 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.39 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.40 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.41 | 1 | [TextEditorUIView](spark-texteditoruiview.md) |
| 0.42 | 1 | [RatingDisplayUIView](spark-ratingdisplayuiview.md) |
| 0.43 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.43 | 1 | [Indicator](../leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) |
| 0.43 | 1 | [Code](../tusen-ai-naive-ui/naive-ui-code.md) |
| 0.43 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.43 | 1 | [NoFormStyle](../ant-design-ant-design/antd-noformstyle.md) |
| 0.43 | 1 | [MiddleText](../leboncoin-spark-android/spark-middletext.md) |
| 0.44 | 1 | [Progress](../tusen-ai-naive-ui/naive-ui-progress.md) |
| 0.44 | 1 | [BadgeUIView](spark-badgeuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift`
- Read on 2026-12-04
- Fingerprint `eba9742ac2a1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
