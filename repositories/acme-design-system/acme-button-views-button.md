---
component: acme/design-system#calibration-views/acme-button-views/src/main/kotlin/com/acme/design/Button.kt:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 92.99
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
  testing: 0.6
  token-compliance: 0.8337
  versioning: null
findings: 5
failing:
  - accessibility-tests
  - edge-case-coverage
  - theme-compatibility
  - typography-tokens
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-angular/src/button/button.component.ts:Button
  - acme/design-system#calibration-uikit/Sources/AcmeButtonUIKit/Button.swift:Button
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-lit/src/Button/Button.ts:Button
  - acme/design-system#calibration-webcomponents/src/Button/Button.ts:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 715a5b9389b2
---

# Button

[← all components](../../README.md) · 93.0 · views · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{1.000, 0.834, 1.000, 1.000, 0.600, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 6 of 8 | 83% |
| API Design | 0.10 | 70% | 6 of 6 | 100% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 3 of 3 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 3 of 3 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Theme compatibility | Design Token Compliance | 25% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Typography tokens | Design Token Compliance | 50% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |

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

3 elements, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialButton  clickable onClick  ·  disabled="(dynamic)"  ·  onClick="(dynamic)"  ·  20 styles, 7 hardcoded
ProgressBar     invisibleToUser="true"  ·  4 styles, 2 hardcoded
ImageView       invisibleToUser="true"  ·  4 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **MaterialButton** — 7 hardcoded style values that could come from design tokens.
- (~) **ProgressBar** — 2 hardcoded style values that could come from design tokens.
- (!) **ImageView** — Image with no alternative text.
- (~) **ImageView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · acme-button-views: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-angular: [0.82, 0.65]
    Button · AcmeButtonUIKit: [0.72, 0.10]
    Button · fixture/calibration-vue: [0.62, 0.76]
    Button · fixture/calibration-lit +1 tied: [0.48, 0.63]
    Button · acme-button: [0.32, 0.53]
    Button · fixture/calibration-svelte4: [0.26, 0.76]
    Button · fixture/calibration-react: [0.14, 0.64]
    Button · AcmeButton: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.33 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.34 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.35 | 2 | [Button · @fixture/calibration-lit](fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.36 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.36 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.37 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.37 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.38 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.39 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.39 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.39 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.40 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.43 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.45 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.45 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.45 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.45 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.45 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.46 | 2 | [IconButtonContrast](../leboncoin-spark-android/spark-iconbuttoncontrast.md), [IconButtonGhost](../leboncoin-spark-android/spark-iconbuttonghost.md) |
| 0.46 | 3 | [IconButtonFilled](../leboncoin-spark-android/spark-iconbuttonfilled.md), [IconButtonOutlined](../leboncoin-spark-android/spark-iconbuttonoutlined.md), [IconButtonTinted](../leboncoin-spark-android/spark-iconbuttontinted.md) |
| 0.47 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.47 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.47 | 1 | [Toggle · @fixture/feature-angular-host](fixture-feature-angular-host-toggle.md) |
| 0.47 | 1 | [TextFieldClearButton](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.48 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.48 | 1 | [CloseIconButton · spark](../leboncoin-spark-android/spark-kotlin-com-adevinta-spark-components-chips-chip-46e1f63c-closeiconbutton.md) |
| 0.48 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.48 | 1 | [CloseIconButton · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) |
| 0.48 | 1 | [ButtonFilled](../leboncoin-spark-android/spark-buttonfilled.md) |
| 0.48 | 1 | [PreviewFileClearButton](../leboncoin-spark-android/spark-previewfileclearbutton.md) |
| 0.48 | 1 | [SparkUICard](../leboncoin-spark-ios/spark-sparkuicard.md) |
| 0.48 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.48 | 1 | [Toggle · @fixture/feature-webcomponents-host](fixture-feature-webcomponents-host-toggle.md) |
| 0.48 | 1 | [TabUIView](../leboncoin-spark-ios/spark-tabuiview.md) |
| 0.48 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `calibration-views/acme-button-views/src/main/kotlin/com/acme/design/Button.kt`
- Read on 2026-12-02
- Fingerprint `715a5b9389b2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
