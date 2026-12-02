---
component: acme/design-system#src/Button/Button.tsx:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 92.64
dimensions:
  accessibility: 1
  api-design: 0.9762
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 0.6296
  performance: 0.9995
  resilience: 0.7143
  security: 1
  testing: 0.8308
  token-compliance: 0.8369
  versioning: null
findings: 5
failing:
  - border-tokens
  - edge-case-coverage
  - text-overflow-handling
  - token-resolution-safety
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
  - acme/ui-components#scoring-button-good/src/Button/Button.tsx:Button
  - acme/storefront#src/components/AppButton.vue:AppButton
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-svelte4/src/Button/Button.svelte:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 274cd6821135
---

# Button

[← all components](../../README.md) · 92.6 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 0.837, 0.976, 1.000, 0.831, 1.000, 1.000, 1.000, 0.630, 0.714, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 | 100% |
| Design Token Compliance | 0.12 | 60% | 5 of 7 | 84% |
| API Design | 0.10 | 70% | 6 of 6 | 98% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 63% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 71% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 24 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Border tokens | Design Token Compliance | 40% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
button          text from computed  ·  aria-busy="(dynamic)"  ·  13 styles, 6 hardcoded
├─ span         when loading is true  ·  aria-hidden="true"  ·  4 styles, 3 hardcoded
└─ span         text from prop
   └─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — 6 hardcoded style values that could come from design tokens.
- (~) **span** — 3 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dialog](acme-react-dialog.md) | 78.0 |

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-react: [0.82, 0.54]
    Button · fixture/scoring-button-good: [0.70, 0.59]
    AppButton: [0.68, 0.10]
    Button · fixture/calibration-vue: [0.56, 0.58]
    Button · fixture/calibration-svelte4: [0.17, 0.58]
    Button · fixture/calibration-lit +1 tied: [0.16, 0.54]
    Button · fixture/calibration-angular: [0.13, 0.55]
    Button · fixture/calibration-svelte: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.23 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.23 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.25 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.31 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.31 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.32 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.33 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.35 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.35 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.36 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.36 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.38 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.38 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.39 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.40 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.41 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.43 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.43 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.43 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.44 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.44 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.45 | 1 | [Badge](acme-react-badge.md) |
| 0.45 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.45 | 1 | [WaStep](../shoelace-style-webawesome/awesome-me-webawesome-wastep.md) |
| 0.46 | 1 | [RouteToRebrandedButton](../leboncoin-spark-android/spark-routetorebrandedbutton.md) |
| 0.46 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.46 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.46 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.46 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.46 | 1 | [Toast](fixture-feature-vue-imported-props-toast.md) |
| 0.46 | 1 | [SparkButtonGhost](../leboncoin-spark-android/spark-sparkbuttonghost.md) |
| 0.47 | 1 | [SparkButtonTertiary](../leboncoin-spark-android/spark-sparkbuttontertiary.md) |
| 0.47 | 1 | [SparkUIButton](../leboncoin-spark-ios/spark-sparkuibutton.md) |
| 0.47 | 1 | [SparkButton](../leboncoin-spark-android/spark-sparkbutton.md) |
| 0.47 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.47 | 1 | [SparkButtonSuccess](../leboncoin-spark-android/spark-sparkbuttonsuccess.md) |
| 0.47 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Button/Button.tsx`
- Read on 2026-12-02
- Fingerprint `274cd6821135`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
