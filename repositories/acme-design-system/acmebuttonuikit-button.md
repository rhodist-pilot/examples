---
component: acme/design-system#calibration-uikit/Sources/AcmeButtonUIKit/Button.swift:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: null
score: 85.35
dimensions:
  accessibility: 0.7647
  api-design: 0.9762
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 0.8333
  security: 1
  testing: 0.6
  token-compliance: 0.7553
  versioning: null
findings: 8
failing:
  - border-tokens
  - edge-case-coverage
  - image-name
  - interaction-tests
  - spacing-tokens
  - style-overrides
  - token-resolution-safety
  - visual-regression-baseline
similar:
  - acme/ios#Sources/AcmeUI/AcmeButton.swift:AcmeButton
  - acme/design-system#calibration-views/acme-button-views/src/main/kotlin/com/acme/design/Button.kt:Button
  - acme/design-system#calibration-swiftui/Sources/AcmeButton/Button.swift:Button
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 46eff0e9a38b
---

# Button

[← all components](../../README.md) · 85.3 · uikit · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{0.765, 0.755, 0.976, 1.000, 0.600, 1.000, 1.000, 1.000, 1.000, 0.833, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 76%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 7 | 76% |
| API Design | 0.10 | 70% | 6 of 6 | 98% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 6 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Border tokens | Design Token Compliance | 50% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Spacing tokens | Design Token Compliance | 50% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).

## What it renders

5 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl                      accessibilityElement="true"  ·  isEnabled="(dynamic)"  ·  value="(dynamic)"  ·  5 styles, 3 hardcoded
└─ UIStackView                 2 styles, 1 hardcoded
   ├─ UIActivityIndicatorView  accessibilityHidden="true"  ·  isHidden="(dynamic)"
   ├─ UIImageView              isHidden="(dynamic)"  ·  1 styles
   └─ UILabel                  text="(dynamic)"  ·  4 styles, 2 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIControl** — 3 hardcoded style values that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (!) **UIImageView** — Image with no alternative text.
- (~) **UILabel** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · AcmeButtonUIKit: [0.93, 0.50] radius: 8, color: #1a7f37
    AcmeButton: [0.82, 0.29]
    Button · acme-button-views: [0.38, 0.65]
    Button · AcmeButton: [0.35, 0.60]
    Button · fixture/calibration-vue: [0.18, 0.75]
    Button · acme-button: [0.14, 0.67]
    Button · acme/react: [0.10, 0.65]
    AppButton: [0.10, 0.10]
    Button · fixture/calibration-lit +1 tied: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.33 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.33 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.35 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.35 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.36 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.36 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.36 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.37 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.37 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.37 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.38 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.38 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.38 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.39 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.40 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.40 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.40 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.41 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.41 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.41 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.41 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.42 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |
| 0.42 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.42 | 1 | [SparkUIButton](../leboncoin-spark-ios/spark-sparkuibutton.md) |
| 0.42 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.43 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.43 | 1 | [SparkUITextLink](../leboncoin-spark-ios/spark-sparkuitextlink.md) |
| 0.43 | 1 | [TabUIView](../leboncoin-spark-ios/spark-tabuiview.md) |
| 0.43 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.43 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.43 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.43 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.43 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.44 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.44 | 1 | [SparkUISlider](../leboncoin-spark-ios/spark-sparkuislider.md) |
| 0.44 | 1 | [SparkUISwitch](../leboncoin-spark-ios/spark-sparkuiswitch.md) |
| 0.44 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.44 | 1 | [Toast](fixture-feature-vue-imported-props-toast.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `calibration-uikit/Sources/AcmeButtonUIKit/Button.swift`
- Read on 2026-12-02
- Fingerprint `46eff0e9a38b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
