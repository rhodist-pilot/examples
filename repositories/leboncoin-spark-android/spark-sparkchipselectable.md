---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:SparkChipSelectable
name: SparkChipSelectable
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 85.28
dimensions:
  accessibility: 0.8333
  api-design: 0.7813
  code-quality: 0.8083
  composition: 1
  dependencies: 1
  documentation: 0.882
  i18n: null
  performance: 0
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-naming
  - semantic-elements
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt:SparkChip
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControl.kt:SegmentWrapper
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/IconButton.kt:IconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationDrawerItem.kt:NavigationDrawerItem
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 95e74a57a50a
---

# SparkChipSelectable

[← all components](../../README.md) · 85.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkChipSelectable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkChipSelectable"]{0.833, 1.000, 0.781, 0.882, 0.892, 0.000, 0.808, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.12 | 60% | 5 of 5 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 78% |
| Documentation | 0.10 | 70% | 6 of 7 | 88% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 81% |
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
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1796 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface  clickable  ·  disabled="(dynamic)"  ·  selected="(dynamic)"  ·  role="Checkbox"  ·  3 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **Surface** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ChipSelectable](spark-chipselectable.md) | 89.9 |

## How it compares

```mermaid
quadrantChart
    title SparkChipSelectable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkChipSelectable: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkChip: [0.82, 0.51]
    SegmentWrapper: [0.36, 0.10]
    IconButton · spark: [0.24, 0.37]
    Tab: [0.19, 0.60]
    NavigationDrawerItem: [0.18, 0.55]
    FilledIconButton +1 tied: [0.11, 0.55]
    OutlinedIconButton: [0.11, 0.57]
    NavigationRailItem: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.18 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.26 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.28 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.29 | 1 | [Tab](spark-tab.md) |
| 0.29 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.30 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.30 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.31 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.32 | 1 | [SparkTab](spark-sparktab.md) |
| 0.32 | 1 | [RadioButtonLabelled](spark-radiobuttonlabelled.md) |
| 0.32 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.33 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.33 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.33 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.34 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.34 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.34 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.34 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.34 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.35 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.35 | 1 | [SparkButtonGhost](spark-sparkbuttonghost.md) |
| 0.35 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.35 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |
| 0.35 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.35 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.36 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.36 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.36 | 1 | [SparkRadioButton](spark-sparkradiobutton.md) |
| 0.37 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.37 | 2 | [SparkButtonText](spark-sparkbuttontext.md), [SparkButtonUnderlined](spark-sparkbuttonunderlined.md) |
| 0.37 | 1 | [SparkButtonDanger](spark-sparkbuttondanger.md) |
| 0.37 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.37 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.38 | 1 | [DropdownMenuItem](spark-dropdownmenuitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/chips/Chip.kt`
- Read on 2026-12-04
- Fingerprint `95e74a57a50a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
