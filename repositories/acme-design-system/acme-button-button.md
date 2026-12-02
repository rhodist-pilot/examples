---
component: acme/design-system#calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 93.6
dimensions:
  accessibility: 1
  api-design: 0.8542
  code-quality: 0.975
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 0.5
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 0.9571
  versioning: null
findings: 4
failing:
  - controlled-uncontrolled-support
  - edge-case-coverage
  - input-naming
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-swiftui/Sources/AcmeButton/Button.swift:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt:BaseSparkButton
  - acme/design-system#calibration-uikit/Sources/AcmeButtonUIKit/Button.swift:Button
  - acme/design-system#calibration-views/acme-button-views/src/main/kotlin/com/acme/design/Button.kt:Button
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 9de4bfd91beb
---

# Button

[← all components](../../README.md) · 93.6 · compose · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 0.957, 0.854, 1.000, 0.831, 1.000, 0.975, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 6 of 6 | 96% |
| API Design | 0.10 | 70% | 5 of 7 | 85% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot), content (slot). |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button                           clickable  ·  disabled="(dynamic)"  ·  role="Button"  ·  3 styles
└─ Row                           6 styles, 1 hardcoded
   ├─ CircularProgressIndicator  when loading is true  ·  invisibleToUser="true"  ·  1 styles
   └─ Icon                       when icon is provided  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · acme-button: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · AcmeButton: [0.82, 0.44]
    BaseSparkButton: [0.43, 0.10]
    Button · AcmeButtonUIKit: [0.35, 0.33]
    Button · acme-button-views: [0.32, 0.49]
    Button · fixture/calibration-react: [0.31, 0.54]
    Button · fixture/scoring-button-good: [0.10, 0.61]
    Button · acme/react: [0.09, 0.48]
    AcmeButton: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.34 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.35 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.36 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.36 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.39 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.39 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.39 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.40 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.41 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.41 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.42 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.42 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.43 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.43 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.44 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.45 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.46 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.47 | 1 | [SparkButtonGhost](../leboncoin-spark-android/spark-sparkbuttonghost.md) |
| 0.47 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.47 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.48 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.48 | 1 | [SparkTextLink](../leboncoin-spark-ios/sparkcomponenttextlink-sparktextlink.md) |
| 0.48 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |
| 0.48 | 1 | [RouteToRebrandedButton](../leboncoin-spark-android/spark-routetorebrandedbutton.md) |
| 0.49 | 2 | [SparkButtonText](../leboncoin-spark-android/spark-sparkbuttontext.md), [SparkButtonUnderlined](../leboncoin-spark-android/spark-sparkbuttonunderlined.md) |
| 0.49 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.49 | 1 | [ConfiguredIconButton](../leboncoin-spark-android/spark-catalog-configurediconbutton.md) |
| 0.49 | 1 | [SparkButtonContrast](../leboncoin-spark-android/spark-sparkbuttoncontrast.md) |
| 0.49 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.49 | 1 | [TabUIView](../leboncoin-spark-ios/spark-tabuiview.md) |
| 0.49 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.49 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.49 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.49 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.49 | 1 | [ConfiguredButton](../leboncoin-spark-android/spark-catalog-configuredbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt`
- Read on 2026-12-02
- Fingerprint `9de4bfd91beb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
