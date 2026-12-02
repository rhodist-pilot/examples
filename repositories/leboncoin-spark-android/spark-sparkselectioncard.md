---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkSelectionCard.kt:SparkSelectionCard
name: SparkSelectionCard
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 81.62
dimensions:
  accessibility: 1
  api-design: 0.8222
  code-quality: 0.9539
  composition: 1
  dependencies: 1
  documentation: 0.6875
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.4
  versioning: null
findings: 8
failing:
  - component-description
  - few-runtime-dependencies
  - input-defaults
  - input-naming
  - typography-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:Card
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/RadioButton.kt:Card
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/popover/Tooltip.kt:TooltipBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/Tab.kt:Tab
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/PermanentDrawerSheet.kt:PermanentDrawerSheet
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: f03dab16dbea
---

# SparkSelectionCard

[← all components](../../README.md) · 81.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkSelectionCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SparkSelectionCard"]{1.000, 0.400, 0.822, 0.688, 0.892, 0.333, 0.954, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 82% |
| Documentation | 0.10 | 70% | 4 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 95% |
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
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: toggle (slot), content (slot). |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SelectionCardContainer  selected="(dynamic)"  ·  disabled="(dynamic)"  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SelectionCardContainer](spark-selectioncardcontainer.md) | — | 70.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Card](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) | 90.6 |
| [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) | 91.3 |
| [Card](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | 91.6 |

## How it compares

```mermaid
quadrantChart
    title SparkSelectionCard
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkSelectionCard: [0.93, 0.50] radius: 8, color: #1a7f37
    Card · spark: [0.82, 0.90]
    Card · spark: [0.80, 0.86]
    TooltipBox: [0.29, 0.55]
    Tab: [0.17, 0.76]
    PermanentDrawerSheet: [0.14, 0.68]
    IconButton: [0.12, 0.69]
    BadgedBox: [0.08, 0.71]
    PermanentNavigationDrawer +1 tied: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.26 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.31 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.33 | 1 | [Tab](spark-tab.md) |
| 0.33 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.33 | 1 | [IconButton](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.34 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.34 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.34 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.34 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.34 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.34 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.34 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.34 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |
| 0.34 | 1 | [SparkTab](spark-sparktab.md) |
| 0.34 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.35 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.35 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.35 | 1 | [Snackbar](spark-snackbar.md) |
| 0.35 | 1 | [Card · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.35 | 1 | [Illustration](spark-illustration.md) |
| 0.35 | 1 | [Image](spark-image.md) |
| 0.35 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.35 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.35 | 1 | [Horizontal](spark-horizontal.md) |
| 0.35 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.35 | 1 | [FileUploadPattern](spark-fileuploadpattern.md) |
| 0.35 | 1 | [SparkTag](spark-sparktag.md) |
| 0.35 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkSelectionCard.kt`
- Read on 2026-12-02
- Fingerprint `f03dab16dbea`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
