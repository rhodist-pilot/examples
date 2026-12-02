---
component: acme/design-system#calibration-swiftui/Sources/AcmeButton/Button.swift:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: null
score: 90.5
dimensions:
  accessibility: 1
  api-design: 0.7619
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.6
  token-compliance: 0.9869
  versioning: null
findings: 6
failing:
  - edge-case-coverage
  - element-access
  - input-naming
  - interaction-tests
  - style-overrides
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt:Button
  - acme/ios#Sources/AcmeUI/AcmeButton.swift:AcmeButton
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
  - acme/design-system#calibration-uikit/Sources/AcmeButtonUIKit/Button.swift:Button
  - acme/design-system#src/Button/Button.tsx:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 11cef78db2b0
---

# Button

[← all components](../../README.md) · 90.5 · swiftui · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 0.987, 0.762, 1.000, 0.600, 1.000, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 7 of 7 | 99% |
| API Design | 0.10 | 70% | 4 of 6 | 76% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot), icon (slot). |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).

## What it renders

5 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
Button              disabled="(dynamic)"  ·  accessibilityValue="(dynamic)"  ·  4 styles
└─ HStack           5 styles
   ├─ ProgressView  when loading is true  ·  accessibilityHidden="true"
   ├─ icon          slot: icon  ·  when icon is provided
   └─ content       slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · AcmeButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · acme-button: [0.82, 0.54]
    AcmeButton: [0.43, 0.28]
    Button · fixture/calibration-react: [0.42, 0.57]
    Button · AcmeButtonUIKit: [0.37, 0.43]
    Button · acme/react: [0.20, 0.53]
    Button · fixture/calibration-svelte: [0.13, 0.59]
    Button · fixture/calibration-vue: [0.09, 0.60]
    IconButton: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.33 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.33 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.33 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.35 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.36 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.36 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.36 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.37 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.37 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.38 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.38 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.40 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.41 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.42 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.42 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.44 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.45 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.45 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.45 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.45 | 1 | [Tag](acmetag-tag.md) |
| 0.46 | 1 | [SparkCircularMeter](../leboncoin-spark-ios/sparkcomponentcircularmeter-sparkcircularmeter.md) |
| 0.46 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.46 | 1 | [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.46 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.46 | 1 | [Badge](acme-react-badge.md) |
| 0.46 | 1 | [MenuTrigger](fixture-feature-barrel-compound-menutrigger.md) |
| 0.46 | 1 | [SparkTextLink](../leboncoin-spark-ios/sparkcomponenttextlink-sparktextlink.md) |
| 0.46 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.47 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.47 | 1 | [SparkAwarenessCard](../leboncoin-spark-ios/sparkcomponentcard-sparkawarenesscard.md) |
| 0.47 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.47 | 1 | [Banner · @fixture/feature-markdown-outliers](fixture-feature-markdown-outliers-banner.md) |
| 0.47 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.47 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.47 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.48 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.48 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `calibration-swiftui/Sources/AcmeButton/Button.swift`
- Read on 2026-12-02
- Fingerprint `11cef78db2b0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
