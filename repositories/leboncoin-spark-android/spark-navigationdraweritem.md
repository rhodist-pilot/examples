---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt:NavigationDrawerItem
name: NavigationDrawerItem
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 80.17
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.5937
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.5
  versioning: null
findings: 9
failing:
  - border-tokens
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-naming
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt:SparkNavigationDrawerItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:FilledIconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:FilledTonalIconButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cecdb9630402
---

# NavigationDrawerItem

[← all components](../../README.md) · 80.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NavigationDrawerItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["NavigationDrawerItem"]{1.000, 0.500, 0.750, 0.594, 0.892, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 50%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 75% |
| Documentation | 0.10 | 70% | 4 of 7 | 59%, below threshold |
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
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: badge (slot). |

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
SparkNavigationDrawerItem  clickable  ·  selected="(dynamic)"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **SparkNavigationDrawerItem** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) | — | 81.2 |

## How it compares

```mermaid
quadrantChart
    title NavigationDrawerItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NavigationDrawerItem: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkNavigationDrawerItem: [0.82, 0.55]
    NavigationRailItem: [0.46, 0.87]
    Tab: [0.45, 0.88]
    FilledIconButton +1 tied: [0.39, 0.80]
    OutlinedIconButton: [0.38, 0.83]
    IconButton · spark: [0.16, 0.80]
    ExtendedFloatingActionButton: [0.09, 0.42]
    RadioButton +1 tied: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.23 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.23 | 1 | [Tab](spark-tab.md) |
| 0.24 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.24 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.27 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.27 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.27 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.27 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.28 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.28 | 1 | [SparkTab](spark-sparktab.md) |
| 0.29 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.29 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.29 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.29 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.30 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.30 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.30 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.31 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.31 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.31 | 1 | [RadioButtonLabelled](spark-radiobuttonlabelled.md) |
| 0.31 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.31 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.32 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.32 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.32 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.33 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.33 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.34 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.34 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.34 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.34 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.34 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.34 | 1 | [UpNavigationIcon](spark-upnavigationicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt`
- Read on 2026-12-02
- Fingerprint `cecdb9630402`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
