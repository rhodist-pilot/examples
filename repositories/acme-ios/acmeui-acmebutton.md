---
component: acme/ios#Sources/AcmeUI/AcmeButton.swift:AcmeButton
name: AcmeButton
repository: acme/ios
origin: written
owner: null
ownerSource: null
version: null
score: 74.75
dimensions:
  accessibility: 0.6923
  api-design: 0.7143
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.8125
  i18n: 0.7778
  performance: 1
  resilience: 1
  security: 1
  testing: 0.3077
  token-compliance: 0.7647
  versioning: null
findings: 14
failing:
  - accessibility-tests
  - button-name
  - changelog
  - color-tokens
  - composed-content
  - edge-case-coverage
  - element-access
  - input-naming
  - interaction-tests
  - style-overrides
  - text-overflow-handling
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-uikit/Sources/AcmeButtonUIKit/Button.swift:Button
  - acme/design-system#calibration-swiftui/Sources/AcmeButton/Button.swift:Button
  - acme/storefront#src/components/AppButton.vue:AppButton
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/Deprecated/ChipUIView.swift:ChipUIView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5ed8a03e56d2
---

# AcmeButton

[← all components](../../README.md) · 74.8 · swiftui · acme/ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AcmeButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AcmeButton"]{0.692, 0.765, 0.714, 0.813, 0.308, 1.000, 1.000, 1.000, 0.778, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 6 of 7 | 76% |
| API Design | 0.10 | 70% | 4 of 6 | 71% |
| Documentation | 0.10 | 70% | 4 of 7 | 81% |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 78% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: action (event). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button              disabled="(dynamic)"  ·  accessibilityValue="(dynamic)"  ·  4 styles
└─ HStack           5 styles
   ├─ ProgressView  when loading is true  ·  accessibilityHidden="true"
   └─ Text          text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Button** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title AcmeButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AcmeButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · AcmeButtonUIKit: [0.82, 0.68]
    Button · AcmeButton: [0.45, 0.77]
    AppButton: [0.29, 0.34]
    Button · fixture/calibration-vue: [0.27, 0.90]
    ChipUIView: [0.21, 0.28]
    Button · fixture/calibration-lit +1 tied: [0.19, 0.86]
    Button · acme/react: [0.10, 0.81]
    Button · fixture/calibration-angular: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.33 | 1 | [Button · AcmeButton](../acme-design-system/acmebutton-button.md) |
| 0.34 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.34 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.35 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.35 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.36 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.36 | 1 | [Button · @fixture/calibration-angular](../acme-design-system/fixture-calibration-angular-button.md) |
| 0.37 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.37 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.38 | 1 | [Button · acme-button-views](../acme-design-system/acme-button-views-button.md) |
| 0.39 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.39 | 1 | [Button · acme-button](../acme-design-system/acme-button-button.md) |
| 0.39 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.40 | 1 | [Button · @fixture/calibration-svelte4](../acme-design-system/fixture-calibration-svelte4-button.md) |
| 0.40 | 1 | [IconButton](../acme-design-system/acme-react-iconbutton.md) |
| 0.40 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.40 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.40 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.40 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.41 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.42 | 1 | [TextFieldClearButton](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.42 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.42 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.42 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.42 | 1 | [Button · @fixture/calibration-svelte](../acme-design-system/fixture-calibration-svelte-button.md) |
| 0.42 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.43 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.43 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.43 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.43 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.44 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.44 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |
| 0.44 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.44 | 1 | [SparkUISlider](../leboncoin-spark-ios/spark-sparkuislider.md) |
| 0.44 | 1 | [SparkUITextLink](../leboncoin-spark-ios/spark-sparkuitextlink.md) |
| 0.44 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.44 | 1 | [SparkTextLink](../leboncoin-spark-ios/sparkcomponenttextlink-sparktextlink.md) |
| 0.45 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Sources/AcmeUI/AcmeButton.swift`
- Read on 2026-12-02
- Fingerprint `5ed8a03e56d2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
