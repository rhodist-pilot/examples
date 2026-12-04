---
component: leboncoin/spark-ios#Modules/Components/Switch/Sources/Core/View/UIKit/SwitchUIView.swift:SwitchUIView
name: SwitchUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 58.41
dimensions:
  accessibility: 0.2308
  api-design: 0.6667
  code-quality: 0.6342
  composition: 1
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: 0.4
  security: 1
  testing: 0.3846
  token-compliance: 0.24
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - color-tokens
  - component-description
  - edge-case-coverage
  - image-name
  - input-defaults
  - interaction-tests
  - keyboard-operability
  - null-tolerance
  - semantic-elements
  - simple-functions
  - small-files
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconUIView.swift:IconUIView
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift:ButtonUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: ca24cefeeeb6
---

# SwitchUIView

[← all components](../../README.md) · 58.4 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SwitchUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SwitchUIView"]{0.231, 0.240, 0.667, 0.571, 0.385, 1.000, 0.634, 1.000, 1.000, 0.400, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 4 | 23%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 38%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 4 of 6 | 63%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isOn / isEnabled. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 41 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Missing optional inputs | Resilience & Error Handling | 40% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| File size | Code Quality | 41% | The component is small enough to read in one sitting. | The component is 657 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What it renders

11 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          1 styles, 1 hardcoded
├─ UIStackView
├─ UIView
├─ UILabel
├─ UIView       value="(dynamic)"
├─ UIStackView
├─ UIView
├─ UIView
├─ UIImageView
├─ UIView
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (!) **UIView** — Interactive, with no accessible name.
- (!) **UIView** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SwitchUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SwitchUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUISnackbar: [0.82, 0.75]
    SparkUITag: [0.43, 0.60]
    SparkUIBadge: [0.35, 0.90]
    IconUIView: [0.23, 0.43]
    ButtonUIView: [0.17, 0.57]
    SnackbarUIView: [0.13, 0.51]
    SparkUISegmentedGauge: [0.09, 0.75]
    SparkUIRatingDisplay +1 tied: [0.08, 0.71]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.25 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.26 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.27 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.28 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.28 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.28 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.28 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.29 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.29 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.29 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.29 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.30 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.30 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.30 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.31 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.31 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.31 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.31 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.31 | 1 | [Indicator](../leboncoin-spark-android/spark-com-adevinta-spark-components-gauge-segmentedgauge-1b7266ed-indicator.md) |
| 0.32 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.32 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.32 | 1 | [ConfiguredHighlightedCard](../leboncoin-spark-android/spark-catalog-configuredhighlightedcard.md) |
| 0.32 | 1 | [ContentView](spark-contentview.md) |
| 0.32 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.32 | 1 | [Badge.Ribbon](../ant-design-ant-design/antd-badge-ribbon.md) |
| 0.33 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.33 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.33 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.33 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.33 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.33 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.34 | 1 | [LabelledDivider](../leboncoin-spark-android/spark-labelleddivider.md) |
| 0.34 | 1 | [OutlinedBorderContainerBox](../leboncoin-spark-android/spark-outlinedbordercontainerbox.md) |
| 0.34 | 1 | [StarUIView](spark-staruiview.md) |
| 0.34 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.34 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.34 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.34 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Switch/Sources/Core/View/UIKit/SwitchUIView.swift`
- Read on 2026-12-04
- Fingerprint `ca24cefeeeb6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
