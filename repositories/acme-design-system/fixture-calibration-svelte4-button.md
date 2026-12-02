---
component: acme/design-system#calibration-svelte4/src/Button/Button.svelte:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.1.0
score: 97.91
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 2
failing:
  - edge-case-coverage
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-angular/src/button/button.component.ts:Button
  - acme/design-system#calibration-lit/src/Button/Button.ts:Button
  - acme/design-system#calibration-webcomponents/src/Button/Button.ts:Button
  - acme/design-system#calibration-svelte/src/Button/Button.svelte:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 89fcb535b75f
---

# Button

[← all components](../../README.md) · 97.9 · svelte · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 1.000, 1.000, 1.000, 0.831, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 | 100% |
| Design Token Compliance | 0.12 | 60% | 8 of 8 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 100% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

4 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
button   onkeydown  ·  aria-busy="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-pressed="(dynamic)"  ·  25 styles, 6 hardcoded
├─ span  when loading is true  ·  aria-hidden="true"
├─ slot  slot: icon
└─ slot  slot: default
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
    Button · fixture/calibration-svelte4: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-vue: [0.82, 0.50]
    Button · fixture/calibration-angular: [0.59, 0.47]
    Button · fixture/calibration-lit +1 tied: [0.53, 0.47]
    Button · fixture/calibration-svelte: [0.42, 0.49]
    Button · fixture/calibration-react: [0.35, 0.47]
    AppButton: [0.12, 0.10]
    Button · fixture/scoring-button-good: [0.09, 0.51]
    Button · acme/react: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.23 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.24 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.26 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.27 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.31 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.31 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.31 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.36 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.40 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.40 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.40 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.41 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.43 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.43 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.44 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.44 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.44 | 1 | [Toggle · @fixture/feature-angular-host](fixture-feature-angular-host-toggle.md) |
| 0.45 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.45 | 1 | [Toggle · @fixture/feature-webcomponents-host](fixture-feature-webcomponents-host-toggle.md) |
| 0.45 | 1 | [TextLinkButton](../leboncoin-spark-android/spark-textlinkbutton.md) |
| 0.45 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.45 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.45 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.46 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.46 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.46 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.46 | 1 | [Field](fixture-feature-lit-base-class-field.md) |
| 0.46 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.46 | 2 | [IconButtonContrast](../leboncoin-spark-android/spark-iconbuttoncontrast.md), [IconButtonGhost](../leboncoin-spark-android/spark-iconbuttonghost.md) |
| 0.46 | 3 | [IconButtonFilled](../leboncoin-spark-android/spark-iconbuttonfilled.md), [IconButtonOutlined](../leboncoin-spark-android/spark-iconbuttonoutlined.md), [IconButtonTinted](../leboncoin-spark-android/spark-iconbuttontinted.md) |
| 0.46 | 1 | [NavigationMenuTrigger](../huntabyte-bits-ui/bits-ui-navigationmenutrigger.md) |
| 0.46 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.46 | 2 | [SparkButtonText](../leboncoin-spark-android/spark-sparkbuttontext.md), [SparkButtonUnderlined](../leboncoin-spark-android/spark-sparkbuttonunderlined.md) |
| 0.46 | 1 | [SparkButtonGhost](../leboncoin-spark-android/spark-sparkbuttonghost.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `calibration-svelte4/src/Button/Button.svelte`
- Read on 2026-12-02
- Fingerprint `89fcb535b75f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
