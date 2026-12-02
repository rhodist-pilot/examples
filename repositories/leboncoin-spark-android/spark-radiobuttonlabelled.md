---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:RadioButtonLabelled
name: RadioButtonLabelled
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 84.91
dimensions:
  accessibility: 0.7895
  api-design: 0.8125
  code-quality: 0.9692
  composition: 0.8
  dependencies: 1
  documentation: 0.6875
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - input-naming
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:SparkRadioButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:RadioButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:Standalone
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:Card
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 59d9524cf87e
---

# RadioButtonLabelled

[← all components](../../README.md) · 84.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RadioButtonLabelled
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioButtonLabelled"]{0.789, 1.000, 0.813, 0.688, 0.892, 0.333, 0.969, 1.000, 1.000, 0.800, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 · 1 could not be checked | 79%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 81% |
| Documentation | 0.10 | 70% | 4 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 97% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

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

2 elements, nested 2 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkToggleLabelledContainer  clickable  ·  disabled="(dynamic)"  ·  role="RadioButton"
└─ RadioButton                clickable  ·  selected="(dynamic)"  ·  disabled="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **SparkToggleLabelledContainer** — Interactive, with no accessible name.
- (!) **RadioButton** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) | — | 80.0 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RadioButtonContentSideExample](spark-catalog-radiobuttoncontentsideexample.md) | 59.8 |
| [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) | 69.2 |

## How it compares

```mermaid
quadrantChart
    title RadioButtonLabelled
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RadioButtonLabelled: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkRadioButton: [0.82, 0.41]
    RadioButton +1 tied: [0.78, 0.60]
    Card · spark: [0.77, 0.65]
    Tab: [0.64, 0.58]
    CheckboxLabelled: [0.62, 0.59]
    NavigationRailItem: [0.36, 0.58]
    ConfiguredRadioButton: [0.17, 0.10]
    Checkbox +1 tied: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.22 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.23 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.24 | 1 | [Tab](spark-tab.md) |
| 0.24 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.26 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.28 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.29 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.29 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.30 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.30 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.30 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.30 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.30 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.30 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.31 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.32 | 1 | [SparkTab](spark-sparktab.md) |
| 0.32 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.32 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.32 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.32 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |
| 0.33 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.33 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.33 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.33 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.34 | 1 | [RouteToRebrandedButton](spark-routetorebrandedbutton.md) |
| 0.34 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.34 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.35 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.35 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.35 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.35 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.35 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.35 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.36 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt`
- Read on 2026-12-02
- Fingerprint `59d9524cf87e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
