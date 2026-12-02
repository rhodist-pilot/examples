---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/UIKit/SparkUIButton.swift:SparkUIButton
name: SparkUIButton
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 73.06
dimensions:
  accessibility: 0.7647
  api-design: 0.8028
  code-quality: 0.95
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.75
  security: 1
  testing: 0.4154
  token-compliance: 0.1143
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - color-tokens
  - edge-case-coverage
  - few-inputs
  - image-name
  - interaction-tests
  - spacing-tokens
  - theme-compatibility
  - typography-tokens
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/UIKit/SparkUIChip.swift:SparkUIChip
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkUITextLink.swift:SparkUITextLink
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/View/UIKit/SparkUISlider.swift:SparkUISlider
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabItemUIView.swift:TabItemUIView
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift:TextLinkUIView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 47aae09868d1
---

# SparkUIButton

[← all components](../../README.md) · 73.1 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUIButton"]{0.765, 0.114, 0.803, 0.786, 0.415, 1.000, 0.950, 1.000, 1.000, 0.750, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 5 | 11%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 80% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 95% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input count | API Design | 40% | The component takes few enough inputs to be understood at a glance. | The component takes 16 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Boolean inputs | API Design | 67% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isLoading / isEnabled / isSelected / isHighlighted. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl       identifier="(dynamic)"  ·  accessibilityElement="true"  ·  isHidden="(dynamic)"  ·  2 styles, 2 hardcoded
├─ UIStackView
├─ UIStackView  1 styles, 1 hardcoded
├─ UIView
├─ UIView
├─ UIImageView
└─ UILabel      2 styles, 2 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIControl** — 2 hardcoded style values that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UILabel** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUIButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIButton: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUIChip: [0.82, 0.53]
    SparkUITextLink: [0.81, 0.54]
    SparkUISlider: [0.78, 0.61]
    TabItemUIView: [0.30, 0.51]
    TextLinkUIView: [0.29, 0.50]
    SparkUITab +1 tied: [0.18, 0.90]
    SparkUICheckbox: [0.11, 0.57]
    TabUIView: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.25 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.26 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.33 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.33 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.34 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX · Spark](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.35 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.36 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.36 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.37 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.37 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.37 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.38 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.38 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.39 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.39 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.39 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.39 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.40 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX · Spark](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.40 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.41 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.41 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.42 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.42 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.42 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.42 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.42 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.43 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.43 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.43 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.45 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.45 | 1 | [MiddleText](../leboncoin-spark-android/spark-middletext.md) |
| 0.45 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.45 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.45 | 1 | [ClearButton](sparkcomponentformfield-clearbutton.md) |
| 0.45 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.45 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.45 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/UIKit/SparkUIButton.swift`
- Read on 2026-12-02
- Fingerprint `47aae09868d1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
