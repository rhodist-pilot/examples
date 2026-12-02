---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonTinted.kt:ButtonTinted
name: ButtonTinted
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 90.6
dimensions:
  accessibility: 1
  api-design: 0.8984
  code-quality: 0.982
  composition: 1
  dependencies: 1
  documentation: 0.8296
  i18n: null
  performance: 0.3334
  resilience: 0.75
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - error-containment
  - few-runtime-dependencies
  - input-naming
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt:ButtonContrast
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonGhost.kt:ButtonGhost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonFilled.kt:ButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonOutlined.kt:ButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonBoost.kt:SparkButtonBoost
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 3d64442c4474
---

# ButtonTinted

[← all components](../../README.md) · 90.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ButtonTinted
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ButtonTinted"]{1.000, 1.000, 0.898, 0.830, 0.892, 0.333, 0.982, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 90% |
| Documentation | 0.10 | 70% | 5 of 7 | 83% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 98% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 75% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RouteToRebrandedButton  when LocalSparkFeatureFlag.current.useRebrandedButtons is true  ·  clickable  ·  disabled="(dynamic)"
BaseSparkButton         clickable  ·  disabled="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **RouteToRebrandedButton** — Interactive, with no accessible name.
- (!) **BaseSparkButton** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BaseSparkButton](spark-basesparkbutton.md) | — | 74.2 |
| [RouteToRebrandedButton](spark-routetorebrandedbutton.md) | — | 83.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ConfiguredButton](spark-catalog-configuredbutton.md) | 63.3 |
| [FileUploadWrapperSamples](spark-fileuploadwrappersamples.md) | 75.3 |

## How it compares

```mermaid
quadrantChart
    title ButtonTinted
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonTinted: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonContrast +1 tied: [0.82, 0.53]
    ButtonFilled: [0.77, 0.63]
    ButtonOutlined: [0.52, 0.10]
    SparkButtonBoost: [0.43, 0.37]
    SparkButtonContrast: [0.43, 0.59]
    SparkButtonAi: [0.19, 0.45]
    SparkButtonPrimary +1 tied: [0.19, 0.55]
    IconButtonContrast +1 tied: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.13 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.17 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.18 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.18 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.22 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.22 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.24 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.24 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.25 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.25 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.25 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.26 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.28 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.28 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.28 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.28 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.29 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.29 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.30 | 1 | [Tab](spark-tab.md) |
| 0.31 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.31 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.31 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.33 | 1 | [RadioButtonLabelled](spark-radiobuttonlabelled.md) |
| 0.33 | 1 | [DropdownMenuItem](spark-dropdownmenuitem.md) |
| 0.33 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.33 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.33 | 1 | [RepeatableIconButton](spark-repeatableiconbutton.md) |
| 0.35 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.35 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.35 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonTinted.kt`
- Read on 2026-12-02
- Fingerprint `3d64442c4474`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
