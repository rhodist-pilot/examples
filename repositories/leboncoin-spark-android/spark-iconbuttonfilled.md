---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonFilled.kt:IconButtonFilled
name: IconButtonFilled
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 91.47
dimensions:
  accessibility: 1
  api-design: 0.9821
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.8125
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 5
failing:
  - composed-content
  - few-runtime-dependencies
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonOutlined.kt:IconButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonTinted.kt:IconButtonTinted
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonContrast.kt:IconButtonContrast
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonGhost.kt:IconButtonGhost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt:ButtonContrast
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 4d9ffbd0040f
---

# IconButtonFilled

[← all components](../../README.md) · 91.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title IconButtonFilled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["IconButtonFilled"]{1.000, 1.000, 0.982, 0.813, 0.892, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 98% |
| Documentation | 0.10 | 70% | 5 of 7 | 81% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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

2 elements, nested 1 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RouteToRebrandedIconButton  when LocalSparkFeatureFlag.current.useRebrandedButtons is true  ·  clickable  ·  disabled="(dynamic)"  ·  1 styles
SparkIconButton             clickable  ·  disabled="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) | — | 83.4 |
| [SparkIconButton](spark-sparkiconbutton.md) | — | 72.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SliderSample](spark-catalog-slidersample.md) | 55.3 |
| [ConfiguredPopover](spark-catalog-configuredpopover.md) | 59.3 |
| [IconButtonBellShakeScenario](spark-catalog-iconbuttonbellshakescenario.md) | 63.1 |
| [ConfiguredIconButton](spark-catalog-configurediconbutton.md) | 63.3 |

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | identical |
| [IconButtonTinted](spark-iconbuttontinted.md) | identical |

## How it compares

```mermaid
quadrantChart
    title IconButtonFilled
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconButtonFilled +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    IconButtonContrast +1 tied: [0.82, 0.53]
    ButtonContrast +1 tied: [0.26, 0.49]
    ButtonFilled: [0.26, 0.57]
    ButtonOutlined: [0.18, 0.10]
    ButtonTinted: [0.17, 0.46]
    SparkButtonContrast: [0.15, 0.54]
    RouteToRebrandedIconButton: [0.11, 0.11]
    Checkbox +1 tied: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.01 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.20 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.21 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.23 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.24 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.24 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.26 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.27 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.27 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.27 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.28 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.28 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.29 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.29 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.29 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.30 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.30 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.30 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.30 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.32 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.32 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.32 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.32 | 1 | [Tab](spark-tab.md) |
| 0.32 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.32 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.32 | 1 | [Card](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.32 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.32 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.32 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.33 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.33 | 1 | [SparkButton](spark-sparkbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonFilled.kt`
- Read on 2026-12-02
- Fingerprint `4d9ffbd0040f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
