---
component: acme/ui-components#scoring-button-good/src/Button/Button.tsx:Button
name: Button
repository: acme/ui-components
origin: written
owner: null
ownerSource: null
version: 3.2.0
score: 99.08
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 0.7778
  performance: 1
  resilience: 1
  security: 1
  testing: 1
  token-compliance: 1
  versioning: null
findings: 0
failing: []
similar:
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
  - acme/design-system#src/Button/Button.tsx:Button
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-svelte4/src/Button/Button.svelte:Button
  - acme/design-system#calibration-lit/src/Button/Button.ts:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 426cb344cb6c
---

# Button

[← all components](../../README.md) · 99.1 · react · acme/ui-components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 0.778, 1.000, 1.000, 1.000}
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
| Testing | 0.12 | 60% | 5 of 5 | 100% |
| Performance | 0.05 | 60% | 5 of 5 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 3 of 3 | 78% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

This component has no findings.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
Component       text from computed  ·  onKeyDown  ·  aria-busy="(dynamic)"  ·  aria-pressed="(dynamic)"  ·  23 styles, 6 hardcoded
├─ span         name "…"  ·  when loading is true  ·  aria-hidden="true"
└─ span         text from prop
   └─ children  text from prop  ·  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Component** — 6 hardcoded style values that could come from design tokens.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · fixture/scoring-button-good: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-react: [0.82, 0.46]
    Button · acme/react: [0.57, 0.42]
    Button · fixture/calibration-vue: [0.47, 0.49]
    Button · fixture/calibration-svelte4: [0.14, 0.49]
    Button · fixture/calibration-lit +1 tied: [0.14, 0.46]
    Button · fixture/calibration-svelte: [0.14, 0.48]
    Button · fixture/calibration-angular: [0.11, 0.46]
    AppButton: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.23 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.25 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.31 | 1 | [Button · @fixture/calibration-svelte4](../acme-design-system/fixture-calibration-svelte4-button.md) |
| 0.31 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.31 | 1 | [Button · @fixture/calibration-svelte](../acme-design-system/fixture-calibration-svelte-button.md) |
| 0.32 | 1 | [Button · @fixture/calibration-angular](../acme-design-system/fixture-calibration-angular-button.md) |
| 0.32 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.38 | 1 | [Button · AcmeButton](../acme-design-system/acmebutton-button.md) |
| 0.39 | 1 | [Button · acme-button](../acme-design-system/acme-button-button.md) |
| 0.39 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.39 | 1 | [Button · acme-button-views](../acme-design-system/acme-button-views-button.md) |
| 0.40 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.40 | 1 | [IconButton](../acme-design-system/acme-react-iconbutton.md) |
| 0.40 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.42 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.44 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.45 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.45 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.46 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.46 | 2 | [SparkButtonText](../leboncoin-spark-android/spark-sparkbuttontext.md), [SparkButtonUnderlined](../leboncoin-spark-android/spark-sparkbuttonunderlined.md) |
| 0.46 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.46 | 1 | [SparkButtonGhost](../leboncoin-spark-android/spark-sparkbuttonghost.md) |
| 0.47 | 1 | [SparkButtonTertiary](../leboncoin-spark-android/spark-sparkbuttontertiary.md) |
| 0.47 | 1 | [SparkButtonSuccess](../leboncoin-spark-android/spark-sparkbuttonsuccess.md) |
| 0.47 | 1 | [TextLinkButton](../leboncoin-spark-android/spark-textlinkbutton.md) |
| 0.47 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.47 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |
| 0.47 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.47 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.47 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.47 | 1 | [SparkButton](../leboncoin-spark-android/spark-sparkbutton.md) |
| 0.47 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.48 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.48 | 1 | [Chip](../acme-design-system/fixture-feature-npm-peers-chip.md) |
| 0.48 | 1 | [SegmentWrapper](../leboncoin-spark-android/spark-segmentwrapper.md) |
| 0.48 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scoring-button-good/src/Button/Button.tsx`
- Read on 2026-12-02
- Fingerprint `426cb344cb6c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
