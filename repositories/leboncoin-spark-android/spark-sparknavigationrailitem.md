---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:SparkNavigationRailItem
name: SparkNavigationRailItem
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 85.39
dimensions:
  accessibility: 1
  api-design: 0.8542
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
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
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-documentation
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:RadioButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:Standalone
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/chips/ChipsConfigurator.kt:ConfiguredChip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 49cf90ca45c0
---

# SparkNavigationRailItem

[← all components](../../README.md) · 85.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkNavigationRailItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkNavigationRailItem"]{1.000, 1.000, 0.854, 0.375, 0.892, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 85% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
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
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: selected, onClick, icon, modifier, enabled, label, alwaysShowLabel, colors, interactionSource. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialNavigationRailItem  clickable  ·  selected="(dynamic)"  ·  disabled="(dynamic)"
└─ Icon                     1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **MaterialNavigationRailItem** — Interactive, with no accessible name.
- (~) **Icon** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MaterialNavigationRailItem | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [NavigationRailItem](spark-navigationrailitem.md) | 88.1 |

## How it compares

```mermaid
quadrantChart
    title SparkNavigationRailItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkNavigationRailItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NavigationRailItem: [0.82, 0.56]
    RadioButton +1 tied: [0.47, 0.57]
    ConfiguredChip: [0.45, 0.10]
    Tab: [0.39, 0.56]
    SparkRadioButton: [0.21, 0.42]
    NavigationDrawerItem: [0.19, 0.39]
    Checkbox +1 tied: [0.17, 0.64]
    IconButton · spark: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.22 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.23 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.24 | 1 | [Tab](spark-tab.md) |
| 0.27 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.28 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.28 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.30 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.30 | 1 | [RadioButtonLabelled](spark-radiobuttonlabelled.md) |
| 0.30 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.31 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.32 | 1 | [SparkTab](spark-sparktab.md) |
| 0.32 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.32 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.32 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.32 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.32 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.32 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.32 | 1 | [Card](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.33 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.33 | 1 | [SparkButton](spark-sparkbutton.md) |
| 0.33 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.34 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.34 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.34 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.34 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.34 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.34 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.34 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.34 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.34 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.35 | 1 | [ConfiguredSwitch](spark-catalog-configuredswitch.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt`
- Read on 2026-12-02
- Fingerprint `49cf90ca45c0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
