---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt:ButtonContrast
name: ButtonContrast
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 90.23
dimensions:
  accessibility: 1
  api-design: 0.8984
  code-quality: 0.9381
  composition: 1
  dependencies: 1
  documentation: 0.7046
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - component-description
  - few-runtime-dependencies
  - input-naming
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonGhost.kt:ButtonGhost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonFilled.kt:ButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonOutlined.kt:ButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonTinted.kt:ButtonTinted
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt:SparkButtonContrast
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 5dd9e5eadf28
---

# ButtonContrast

[← all components](../../README.md) · 90.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ButtonContrast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ButtonContrast"]{1.000, 1.000, 0.898, 0.705, 0.892, 0.333, 0.938, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 90% |
| Documentation | 0.10 | 70% | 5 of 7 | 70% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 94% |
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
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| File size | Code Quality | 63% | The component is small enough to read in one sitting. | The component is 523 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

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

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ButtonGhost](spark-buttonghost.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ButtonContrast
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonContrast +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonFilled: [0.82, 0.66]
    ButtonOutlined: [0.48, 0.10]
    ButtonTinted: [0.45, 0.52]
    SparkButtonContrast: [0.39, 0.62]
    SparkButtonAi: [0.17, 0.47]
    SparkButtonPrimary +1 tied: [0.17, 0.57]
    IconButtonContrast +1 tied: [0.09, 0.61]
    IconButtonFilled +2 tied: [0.08, 0.57]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ButtonGhost](spark-buttonghost.md) |
| 0.04 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.12 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.12 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.14 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.19 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.19 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.20 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.20 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.22 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.22 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.22 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.22 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.23 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.25 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.25 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.25 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.25 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.26 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.26 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.28 | 1 | [Tab](spark-tab.md) |
| 0.28 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.29 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.29 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.30 | 1 | [RadioButtonLabelled](spark-radiobuttonlabelled.md) |
| 0.30 | 1 | [DropdownMenuItem](spark-dropdownmenuitem.md) |
| 0.31 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.32 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.32 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.33 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.33 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.34 | 1 | [SparkButton](spark-sparkbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt`
- Read on 2026-12-02
- Fingerprint `5dd9e5eadf28`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
