---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:ModalScaffold
name: ModalScaffold
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 78.05
dimensions:
  accessibility: null
  api-design: 0.7918
  code-quality: 0.89
  composition: 1
  dependencies: 1
  documentation: 0.767
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.4
  versioning: null
findings: 9
failing:
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - few-todos
  - input-naming
  - small-files
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:LargeTopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:MediumTopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightElevated
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightFlat
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightOutlined
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: a69dc69f2cfd
---

# ModalScaffold

[← all components](../../README.md) · 78.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ModalScaffold
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ModalScaffold"]{0.400, 0.792, 0.767, 0.892, 0.333, 0.890, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 5 of 7 | 77% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 14% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: snackbarHost (slot), mainButton (slot), supportButton (slot), title (slot), actions (slot), content (slot). |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| File size | Code Quality | 64% | The component is small enough to read in one sitting. | The component is 516 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 1 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DialogScaffold               when isFoldableOrTablet  ·  1 styles
PhoneLandscapeModalScaffold  when isPhoneLandscape  ·  1 styles
PhonePortraitModalScaffold   otherwise  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [DialogScaffold](spark-dialogscaffold.md) | — | 66.8 |
| [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) | — | 67.2 |
| [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) | — | 74.7 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ColorPickerDialog](spark-catalog-colorpickerdialog.md) | 46.0 |
| [ModalSample](spark-catalog-modalsample.md) | 49.1 |
| [EdgeToEdgeExample](spark-catalog-edgetoedgeexample.md) | 50.7 |
| [IconPickerDialog](spark-catalog-iconpickerdialog.md) | 54.7 |

## How it compares

```mermaid
quadrantChart
    title ModalScaffold
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ModalScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    LargeTopAppBar +1 tied: [0.82, 0.60]
    HighlightElevated +1 tied: [0.78, 0.23]
    HighlightOutlined: [0.54, 0.10]
    TooltipBox: [0.38, 0.66]
    Elevated +1 tied: [0.22, 0.23]
    CenterAlignedTopAppBar +1 tied: [0.15, 0.60]
    Outlined: [0.09, 0.10]
    ListItem +1 tied: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.30 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.31 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.32 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.32 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.32 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.33 | 1 | [Outlined](spark-outlined.md) |
| 0.33 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.33 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.33 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.33 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.33 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.34 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.34 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.34 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.34 | 1 | [BottomSheet](spark-bottomsheet.md) |
| 0.34 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.34 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.34 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.35 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.35 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.35 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.35 | 1 | [SparkTag](spark-sparktag.md) |
| 0.35 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.35 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.36 | 1 | [AnimatedNullableVisibility](spark-catalog-animatednullablevisibility.md) |
| 0.36 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt`
- Read on 2026-12-02
- Fingerprint `a69dc69f2cfd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
