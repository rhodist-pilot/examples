---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt:SparkNavigationDrawerItem
name: SparkNavigationDrawerItem
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 81.15
dimensions:
  accessibility: 1
  api-design: 0.7571
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: 0.6667
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.8
  versioning: null
findings: 11
failing:
  - border-tokens
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - text-overflow-handling
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt:NavigationDrawerItem
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/chips/ChipsConfigurator.kt:ConfiguredChip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:Card
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 00ebbdc1b831
---

# SparkNavigationDrawerItem

[← all components](../../README.md) · 81.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkNavigationDrawerItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkNavigationDrawerItem"]{1.000, 0.800, 0.757, 0.375, 0.892, 0.333, 1.000, 1.000, 0.667, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 5 | 80% |
| API Design | 0.10 | 70% | 4 of 6 | 76% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: label, selected, onClick, modifier, icon, badge, shape, colors, interactionSource. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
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

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialNavigationDrawerItem  clickable  ·  selected="(dynamic)"  ·  1 styles
└─ Text                       text from prop  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **MaterialNavigationDrawerItem** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MaterialNavigationDrawerItem | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [NavigationDrawerItem](spark-navigationdraweritem.md) | 80.2 |

## How it compares

```mermaid
quadrantChart
    title SparkNavigationDrawerItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkNavigationDrawerItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationDrawerItem: [0.82, 0.47]
    ConfiguredChip: [0.25, 0.10]
    Tab: [0.22, 0.69]
    NavigationRailItem: [0.22, 0.69]
    Card · spark: [0.18, 0.76]
    OutlinedIconButton: [0.18, 0.66]
    FilledIconButton +1 tied: [0.18, 0.64]
    SparkTab: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.29 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.29 | 1 | [Tab](spark-tab.md) |
| 0.29 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.30 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.30 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.30 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.32 | 1 | [SparkTab](spark-sparktab.md) |
| 0.32 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.32 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.33 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.33 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.33 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.33 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.34 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.34 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.34 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.34 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.34 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.34 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.34 | 1 | [SnackbarAction](spark-snackbaraction.md) |
| 0.35 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.35 | 1 | [RadioButtonLabelled](spark-radiobuttonlabelled.md) |
| 0.36 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.36 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.36 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.36 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.36 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.36 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.36 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.36 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.37 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.37 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.37 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.37 | 1 | [IconButtonFilled](spark-iconbuttonfilled.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt`
- Read on 2026-12-02
- Fingerprint `00ebbdc1b831`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
