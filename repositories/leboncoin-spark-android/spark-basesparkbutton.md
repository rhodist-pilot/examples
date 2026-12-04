---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt:BaseSparkButton
name: BaseSparkButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 81.29
dimensions:
  accessibility: 0.8261
  api-design: 0.8333
  code-quality: 0.7708
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - button-name
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-compose/acme-button/src/main/kotlin/com/acme/design/Button.kt:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIconButton
  - acme/design-system#src/Button/Button.tsx:Button
  - acme/ui-components#scoring-button-good/src/Button/Button.tsx:Button
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 47bfc1c36695
---

# BaseSparkButton

[← all components](../../README.md) · 81.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title BaseSparkButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["BaseSparkButton"]{0.826, 1.000, 0.833, 0.500, 0.892, 0.000, 0.771, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 83% |
| Design Token Compliance | 0.12 | 60% | 7 of 7 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 83% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClick, colors, modifier, size, enabled, elevation, shape, border, icon, iconSide, isLoading, contentPadding, interactionSource, atEnd, content. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 4738 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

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
| [SnackbarAction](spark-snackbaraction.md) | 75.0 |
| [SparkButton](spark-sparkbutton.md) | 81.9 |
| [SparkButtonDanger](spark-sparkbuttondanger.md) | 83.3 |
| [SparkButtonSuccess](spark-sparkbuttonsuccess.md) | 83.3 |
| [ButtonOutlined](spark-buttonoutlined.md) | 83.8 |
| [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) | 84.4 |
| [SparkButtonTertiary](spark-sparkbuttontertiary.md) | 86.0 |
| [TextLinkButton](spark-textlinkbutton.md) | 86.3 |
| [SparkButtonBoost](spark-sparkbuttonboost.md) | 86.4 |
| [SparkButtonText](spark-sparkbuttontext.md) | 86.4 |
| [SparkButtonAi](spark-sparkbuttonai.md) | 87.9 |
| [SparkButtonPrimary](spark-sparkbuttonprimary.md) | 89.7 |
| [SparkButtonSecondary](spark-sparkbuttonsecondary.md) | 89.7 |
| [ButtonContrast](spark-buttoncontrast.md) | 90.5 |
| [SparkButtonContrast](spark-sparkbuttoncontrast.md) | 90.5 |
| [SparkButtonGhost](spark-sparkbuttonghost.md) | 90.5 |
| [ButtonTinted](spark-buttontinted.md) | 90.9 |
| [ButtonGhost](spark-buttonghost.md) | 92.5 |
| [ButtonFilled](spark-buttonfilled.md) | 93.2 |

## How it compares

```mermaid
quadrantChart
    title BaseSparkButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BaseSparkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · acme-button: [0.82, 0.79]
    Button · spark: [0.76, 0.59]
    TextFieldIconButton: [0.37, 0.64]
    Button · acme/react: [0.37, 0.76]
    Button · fixture/scoring-button-good: [0.27, 0.90]
    Button · fixture/calibration-react: [0.22, 0.82]
    SparkButtonTertiary: [0.11, 0.61]
    SparkButtonText +1 tied: [0.08, 0.59]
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
| 0.39 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.40 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.41 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.41 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.41 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.41 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.42 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.42 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.42 | 1 | [Button · AcmeButton](../acme-design-system/acmebutton-button.md) |
| 0.43 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.43 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.43 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.43 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.43 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.43 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.43 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.44 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.44 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.44 | 1 | [Button · acme-button-views](../acme-design-system/acme-button-views-button.md) |
| 0.45 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.45 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.45 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.45 | 1 | [Button · @fixture/calibration-svelte4](../acme-design-system/fixture-calibration-svelte4-button.md) |
| 0.45 | 1 | [IconButton · @acme/react](../acme-design-system/acme-react-iconbutton.md) |
| 0.45 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.45 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.45 | 1 | [Popover](spark-popover.md) |
| 0.46 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.46 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.46 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.46 | 1 | [Button · @fixture/calibration-svelte](../acme-design-system/fixture-calibration-svelte-button.md) |
| 0.46 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/buttons/Button.kt`
- Read on 2026-12-04
- Fingerprint `47bfc1c36695`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
