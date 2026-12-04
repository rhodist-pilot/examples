---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabItemUIView.swift:TabItemUIView
name: TabItemUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.2
dimensions:
  accessibility: 0.8
  api-design: 0.6333
  code-quality: 0.9814
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.4286
  security: 1
  testing: 0.6769
  token-compliance: 0.0743
  versioning: 1
findings: 12
failing:
  - boolean-input-hygiene
  - color-tokens
  - edge-case-coverage
  - few-hardcoded-values
  - image-name
  - input-defaults
  - interaction-tests
  - null-tolerance
  - spacing-tokens
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/Deprecated/ChipUIView.swift:ChipUIView
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift:SparkUIChip
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/UIKit/SparkUIButton.swift:SparkUIButton
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift:TextLinkUIView
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkUITextLink.swift:SparkUITextLink
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: f9134026f61f
---

# TabItemUIView

[← all components](../../README.md) · 73.2 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabItemUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TabItemUIView"]{0.800, 0.074, 0.633, 0.786, 0.677, 1.000, 0.981, 1.000, 1.000, 0.429, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 80% |
| Design Token Compliance | 0.12 | 60% | 0 of 5 | 7%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 63%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 43%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isSelected / isEnabled. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 43% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Hardcoded values | Design Token Compliance | 52% | The component's styles carry few values that a token change cannot reach. | Reduce the total hardcoded style values (12 found). Each one is a value that cannot respond to a token change. |

## What it renders

7 elements, nested 3 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl          accessibilityElement="true"  ·  identifier="(dynamic)"  ·  text="(dynamic)"
├─ UIView          1 styles, 1 hardcoded
├─ UIView
├─ UIStackView     5 styles, 5 hardcoded
│  ├─ UIImageView  isHidden="(dynamic)"  ·  2 styles, 2 hardcoded
│  └─ UILabel      text="(dynamic)"  ·  isHidden="(dynamic)"  ·  4 styles, 4 hardcoded
└─ UIAction
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 5 hardcoded style values that could come from design tokens.
- (!) **UIImageView** — Image with no alternative text.
- (~) **UIImageView** — 2 hardcoded style values that could come from design tokens.
- (~) **UILabel** — 4 hardcoded style values that could come from design tokens.
- (!) **UIAction** — Interactive, with no accessible name.
- (!) **UIAction** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TabItemUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabItemUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipUIView: [0.82, 0.10]
    SparkUIChip: [0.51, 0.48]
    SparkUIButton: [0.48, 0.49]
    TextLinkUIView: [0.39, 0.48]
    SparkUITextLink: [0.31, 0.58]
    CheckboxUIView: [0.17, 0.42]
    SparkUICheckbox: [0.14, 0.66]
    SparkUISlider: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.24 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.25 | 1 | [SparkUIButton](spark-sparkuibutton.md) |
| 0.26 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.27 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.30 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.30 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.31 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.32 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.32 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.33 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.34 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.34 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.34 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.34 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.36 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.36 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.36 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.37 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.37 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.38 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.38 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX · Spark](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.38 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.39 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.39 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.39 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.39 | 1 | [Button](../acme-design-system/acmebuttonuikit-button.md) |
| 0.39 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX · Spark](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.39 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.40 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.40 | 1 | [ClearButton](sparkcomponentformfield-clearbutton.md) |
| 0.40 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.41 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.41 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.42 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.42 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.42 | 1 | [EmptyExamplesState](../leboncoin-spark-android/spark-catalog-emptyexamplesstate.md) |
| 0.42 | 1 | [MiddleText](../leboncoin-spark-android/spark-middletext.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabItemUIView.swift`
- Read on 2026-12-04
- Fingerprint `f9134026f61f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
