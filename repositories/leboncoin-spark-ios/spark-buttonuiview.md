---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift:ButtonUIView
name: ButtonUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 63.22
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5143
  i18n: 1
  performance: 1
  resilience: 0
  security: 1
  testing: 0.54
  token-compliance: 0.24
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - color-tokens
  - component-description
  - edge-case-coverage
  - input-defaults
  - null-tolerance
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - acme/design-system#installed-pods/Sources/Storefront/PriceTag.swift:PriceTag
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarMainUIViewDeprecated.swift:ProgressBarMainUIViewDeprecated
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/UIKit/SparkUIDivider.swift:SparkUIDivider
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/Card/Integration/CardComponentUIView.swift:ContentView
  - AcmeKit#Sources/Badge.swift:Badge
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: c5b732e80776
---

# ButtonUIView

[← all components](../../README.md) · 63.2 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ButtonUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ButtonUIView"]{0.240, 0.667, 0.514, 0.540, 1.000, 1.000, 1.000, 1.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 4 of 6 | 51%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isEnabled / isSelected / isHighlighted. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## What it renders

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ButtonMainUIView  identifier="(dynamic)"
├─ UIStackView
├─ UIView         isHidden="(dynamic)"
└─ UILabel        1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UILabel** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ButtonMainUIView](spark-buttonmainuiview.md) | — | 68.8 |

## How it compares

```mermaid
quadrantChart
    title ButtonUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.82, 0.41]
    ProgressBarMainUIViewDeprecated: [0.50, 0.68]
    SparkUIDivider: [0.49, 0.77]
    ContentView: [0.37, 0.90]
    Badge: [0.23, 0.54]
    SparkUIBadge: [0.18, 0.85]
    ProgressBarContainerUIView: [0.11, 0.74]
    SpinnerUIView: [0.08, 0.59]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.24 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.24 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.25 | 1 | [ContentView](spark-contentview.md) |
| 0.26 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.26 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.26 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.27 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.27 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.27 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.27 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.27 | 1 | [Toc](../huntabyte-bits-ui/docs-toc.md) |
| 0.27 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.27 | 1 | [DividerSeparatorUIView](spark-dividerseparatoruiview.md) |
| 0.27 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.28 | 1 | [SparkUIProgressBarIndeterminate](spark-sparkuiprogressbarindeterminate.md) |
| 0.28 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.28 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.28 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.28 | 1 | [ButtonImageView](sparkcomponentbutton-buttonimageview.md) |
| 0.28 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.28 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.28 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.28 | 1 | [A11YLabel](spark-a11ylabel.md) |
| 0.28 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.28 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.28 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.28 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.28 | 1 | [SparkUIProgressBar](spark-sparkuiprogressbar.md) |
| 0.28 | 1 | [TypographyItemView](sparkdemo-typographyitemview.md) |
| 0.28 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.28 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.28 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.28 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.28 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.28 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.28 | 2 | [SliderDemo](../huntabyte-bits-ui/docs-sliderdemo.md), [SliderDemoVertical](../huntabyte-bits-ui/docs-sliderdemovertical.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Button/ButtonUIView.swift`
- Read on 2026-12-04
- Fingerprint `c5b732e80776`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
