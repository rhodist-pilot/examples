---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt:BaseSparkButton
name: BaseSparkButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 73.79
dimensions:
  accessibility: 0.8
  api-design: 0.8333
  code-quality: 0.7708
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.3125
  versioning: null
findings: 13
failing:
  - border-tokens
  - button-name
  - color-tokens
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - shadow-tokens
  - small-files
  - spacing-tokens
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIconButton
  - acme/design-system#src/Button/Button.tsx:Button
  - acme/ui-components#scoring-button-good/src/Button/Button.tsx:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4325ad5431bd
---

# BaseSparkButton

[← all components](../../README.md) · 73.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title BaseSparkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["BaseSparkButton"]{0.800, 0.313, 0.833, 0.500, 0.892, 0.333, 0.771, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 · 1 could not be checked | 80% |
| Design Token Compliance | 0.12 | 60% | 3 of 7 | 31%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 83% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClick, colors, modifier, size, enabled, elevation, shape, border, icon, iconSide, isLoading, contentPadding, interactionSource, atEnd, content. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 4738 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

12 elements, nested 5 deep: 1 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Button                                 clickable  ·  disabled="(dynamic)"  ·  3 styles
├─ AnimatedVisibility
│  └─ Row
│     ├─ Box
│     │  └─ CircularProgressIndicator  1 styles
│     └─ Spacer
├─ Icon                                when icon is provided and iconSide is 'START'  ·  1 styles
├─ Spacer                              when icon is provided and iconSide is 'START'
├─ ProvideTextStyle
│  └─ Row
├─ Spacer                              when icon is provided and iconSide is 'END'
└─ Icon                                when icon is provided and iconSide is 'END'  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Button** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |
| ProvideTextStyle | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TextLinkButton](spark-textlinkbutton.md) | 76.6 |
| [SnackbarAction](spark-snackbaraction.md) | 76.8 |
| [SparkButton](spark-sparkbutton.md) | 77.4 |
| [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) | 83.0 |
| [ButtonOutlined](spark-buttonoutlined.md) | 83.3 |
| [SparkButtonText](spark-sparkbuttontext.md) | 85.0 |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | 85.1 |
| [SparkButtonSuccess](spark-sparkbuttonsuccess.md) | 85.1 |
| [SparkButtonTertiary](spark-sparkbuttontertiary.md) | 87.8 |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | 88.2 |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | 88.5 |
| [SparkButtonAi](spark-sparkbuttonai.md) | 89.7 |
| [ButtonContrast](spark-buttoncontrast.md) | 90.2 |
| [ButtonTinted](spark-buttontinted.md) | 90.6 |
| [SparkButtonPrimary](spark-sparkbuttonprimary.md) | 91.5 |
| [SparkButtonSecondary](spark-sparkbuttonsecondary.md) | 91.5 |
| [ButtonGhost](spark-buttonghost.md) | 92.2 |
| [SparkButtonContrast](spark-sparkbuttoncontrast.md) | 92.3 |
| [ButtonFilled](spark-buttonfilled.md) | 92.9 |

## How it compares

```mermaid
quadrantChart
    title BaseSparkButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BaseSparkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · acme-button: [0.82, 0.81]
    Button · spark: [0.75, 0.64]
    TextFieldIconButton: [0.37, 0.57]
    Button · acme/react: [0.36, 0.80]
    Button · fixture/scoring-button-good: [0.25, 0.90]
    Button · fixture/calibration-react: [0.20, 0.85]
    SparkButtonTertiary: [0.10, 0.72]
    SparkButtonText +1 tied: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.34 | 1 | [Button · acme-button](../acme-design-system/acme-button-button.md) |
| 0.35 | 1 | [Button · spark](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.38 | 1 | [TextFieldIconButton](spark-textfieldiconbutton.md) |
| 0.38 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.40 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.40 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.41 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.41 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.41 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.41 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.42 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.42 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.42 | 1 | [Button · AcmeButton](../acme-design-system/acmebutton-button.md) |
| 0.43 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.43 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.43 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.43 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.43 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.43 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.44 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.44 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.44 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.45 | 1 | [Button · acme-button-views](../acme-design-system/acme-button-views-button.md) |
| 0.45 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.45 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.45 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.45 | 1 | [IconButton · @acme/react](../acme-design-system/acme-react-iconbutton.md) |
| 0.45 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.45 | 1 | [Popover](spark-popover.md) |
| 0.45 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.45 | 1 | [Button · @fixture/calibration-svelte4](../acme-design-system/fixture-calibration-svelte4-button.md) |
| 0.46 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.46 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.46 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.46 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.46 | 1 | [Button · @fixture/calibration-svelte](../acme-design-system/fixture-calibration-svelte-button.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt`
- Read on 2026-12-02
- Fingerprint `4325ad5431bd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
