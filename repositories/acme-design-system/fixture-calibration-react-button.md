---
component: acme/design-system#calibration-react/src/Button/Button.tsx:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.1.0
score: 95.64
dimensions:
  accessibility: 1
  api-design: 0.9524
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 0.7778
  performance: 1
  resilience: 0.8333
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 3
failing:
  - edge-case-coverage
  - input-naming
  - visual-regression-baseline
similar:
  - acme/ui-components#scoring-button-good/src/Button/Button.tsx:Button
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#src/Button/Button.tsx:Button
  - acme/design-system#calibration-svelte/src/Button/Button.svelte:Button
  - acme/design-system#calibration-lit/src/Button/Button.ts:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: f5dcb7d314c3
---

# Button

[← all components](../../README.md) · 95.6 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 1.000, 0.952, 1.000, 0.831, 1.000, 1.000, 1.000, 0.778, 0.833, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 | 100% |
| Design Token Compliance | 0.12 | 60% | 8 of 8 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 95% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 3 of 3 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 3 of 3 | 78% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
button       text from computed  ·  onKeyDown  ·  aria-busy="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-pressed="(dynamic)"  ·  25 styles, 6 hardcoded
├─ span      when loading is true  ·  aria-hidden="true"
└─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — 6 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · fixture/calibration-react: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/scoring-button-good: [0.82, 0.55]
    Button · fixture/calibration-vue: [0.77, 0.53]
    Button · acme/react: [0.63, 0.46]
    Button · fixture/calibration-svelte: [0.39, 0.52]
    Button · fixture/calibration-lit +1 tied: [0.27, 0.50]
    Button · fixture/calibration-svelte4: [0.26, 0.53]
    Button · fixture/calibration-angular: [0.22, 0.50]
    AppButton: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.19 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.21 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.25 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.27 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.27 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.27 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.30 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.33 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.36 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.36 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.37 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.37 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.38 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.40 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.42 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.42 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.44 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.44 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.44 | 2 | [SparkButtonText](../leboncoin-spark-android/spark-sparkbuttontext.md), [SparkButtonUnderlined](../leboncoin-spark-android/spark-sparkbuttonunderlined.md) |
| 0.44 | 1 | [SparkButtonGhost](../leboncoin-spark-android/spark-sparkbuttonghost.md) |
| 0.45 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.45 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.45 | 1 | [SparkButtonTertiary](../leboncoin-spark-android/spark-sparkbuttontertiary.md) |
| 0.45 | 1 | [SparkButtonSuccess](../leboncoin-spark-android/spark-sparkbuttonsuccess.md) |
| 0.45 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |
| 0.45 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.45 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.45 | 1 | [Card](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.45 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.45 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.45 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.46 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.46 | 1 | [ButtonFilled](../leboncoin-spark-android/spark-buttonfilled.md) |
| 0.46 | 1 | [SegmentWrapper](../leboncoin-spark-android/spark-segmentwrapper.md) |
| 0.46 | 1 | [RouteToRebrandedButton](../leboncoin-spark-android/spark-routetorebrandedbutton.md) |
| 0.46 | 1 | [Badge](acme-react-badge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `calibration-react/src/Button/Button.tsx`
- Read on 2026-12-02
- Fingerprint `f5dcb7d314c3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
