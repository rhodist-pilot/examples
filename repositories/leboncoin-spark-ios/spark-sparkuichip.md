---
component: leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift:SparkUIChip
name: SparkUIChip
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 72.77
dimensions:
  accessibility: 0.8
  api-design: 0.6907
  code-quality: 0.9731
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.4444
  security: 1
  testing: 0.4154
  token-compliance: 0.2514
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - edge-case-coverage
  - image-name
  - input-defaults
  - interaction-tests
  - null-tolerance
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkUITextLink.swift:SparkUITextLink
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxUIView.swift:CheckboxUIView
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/Checkbox/View/UIKit/SparkUICheckbox.swift:SparkUICheckbox
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift:SparkUISlider
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift:TextLinkUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 8be58dc25a20
---

# SparkUIChip

[← all components](../../README.md) · 72.8 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIChip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIChip"]{0.800, 0.251, 0.691, 0.786, 0.415, 1.000, 0.973, 1.000, 1.000, 0.444, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 80% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 69%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 97% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 44%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isSelected / isHighlighted / isEnabled. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 44% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 44% | Every optional input can be left out without breaking the component. | Add defensive access for the 5 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What it renders

7 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl       accessibilityElement="true"
├─ UIStackView  2 styles, 2 hardcoded
├─ UIStackView  isHidden="(dynamic)"  ·  1 styles, 1 hardcoded
├─ UILabel
├─ UIImageView
├─ UIStackView
└─ UIView
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIStackView** — 2 hardcoded style values that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUIChip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIChip: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUITextLink: [0.82, 0.64]
    CheckboxUIView: [0.71, 0.41]
    SparkUICheckbox: [0.42, 0.75]
    SparkUISlider: [0.24, 0.52]
    TextLinkUIView: [0.24, 0.49]
    SparkUIRadioButton: [0.22, 0.90]
    SparkUISwitch: [0.14, 0.61]
    SparkUIButton: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.17 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.20 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.22 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.22 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.22 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.23 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.24 | 1 | [SparkUIButton](spark-sparkuibutton.md) |
| 0.24 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.25 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.27 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.27 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.28 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.28 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.29 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.30 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.30 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.32 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.32 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.32 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.32 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX · Spark](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.33 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.34 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.35 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.35 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX · Spark](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.36 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.36 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.37 | 1 | [TextEditorUIView](spark-texteditoruiview.md) |
| 0.37 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.37 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.37 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.37 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.37 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.38 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.38 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.38 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.38 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.38 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift`
- Read on 2026-12-04
- Fingerprint `8be58dc25a20`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
