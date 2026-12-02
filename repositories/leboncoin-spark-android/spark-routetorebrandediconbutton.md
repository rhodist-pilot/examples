---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonStyleMapper.kt:RouteToRebrandedIconButton
name: RouteToRebrandedIconButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 83.44
dimensions:
  accessibility: 1
  api-design: 0.9857
  code-quality: 0.9875
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-documentation
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:Checkbox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:Standalone
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/buttons/ButtonContrast.kt:SparkButtonContrast
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonFilled.kt:IconButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonOutlined.kt:IconButtonOutlined
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 06f917e54b84
---

# RouteToRebrandedIconButton

[← all components](../../README.md) · 83.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RouteToRebrandedIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RouteToRebrandedIconButton"]{1.000, 1.000, 0.986, 0.071, 0.892, 0.333, 0.988, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 6 | 99% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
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
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: intent, style, icon, onClick, enabled, isLoading, size, contentDescription, interactionSource, atEnd, modifier. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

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

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkIconButton  clickable  ·  disabled="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkIconButton](spark-sparkiconbutton.md) | — | 72.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [IconButtonFilled](spark-iconbuttonfilled.md) | 91.5 |
| [IconButtonOutlined](spark-iconbuttonoutlined.md) | 91.5 |
| [IconButtonTinted](spark-iconbuttontinted.md) | 91.5 |
| [IconButtonContrast](spark-iconbuttoncontrast.md) | 92.2 |
| [IconButtonGhost](spark-iconbuttonghost.md) | 92.2 |

## How it compares

```mermaid
quadrantChart
    title RouteToRebrandedIconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RouteToRebrandedIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox +1 tied: [0.82, 0.89]
    SparkButtonContrast: [0.31, 0.90]
    IconButtonFilled +2 tied: [0.20, 0.86]
    IconButtonContrast +1 tied: [0.19, 0.89]
    RadioButton +1 tied: [0.17, 0.74]
    SparkCheckbox: [0.15, 0.46]
    SparkButtonDanger: [0.08, 0.57]
    SparkButtonPrimary +1 tied: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.24 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.26 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.26 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.26 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.26 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.27 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.27 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.27 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.27 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.28 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.28 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.29 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.29 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.29 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.29 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.29 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.30 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.30 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.30 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.30 | 1 | [Card](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.31 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.31 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.31 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.31 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.31 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.31 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.32 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.32 | 1 | [Tab](spark-tab.md) |
| 0.32 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.32 | 1 | [SnackbarAction](spark-snackbaraction.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonStyleMapper.kt`
- Read on 2026-12-02
- Fingerprint `06f917e54b84`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
