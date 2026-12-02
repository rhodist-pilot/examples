---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroup.kt:TabGroup
name: TabGroup
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 77.07
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.9433
  composition: 1
  dependencies: 1
  documentation: 0.6875
  i18n: 0
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - error-containment
  - few-runtime-dependencies
  - input-naming
  - loading-state-handling
  - locale-aware-formatting
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroup.kt:SparkTabGroup
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleNavigationDrawer.kt:DismissibleNavigationDrawer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalNavigationDrawer.kt:ModalNavigationDrawer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/snackbars/SnackbarHost.kt:SnackbarHost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:DismissibleDrawerSheet
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 370ac8b4c085
---

# TabGroup

[← all components](../../README.md) · 77.1 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TabGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabGroup"]{1.000, 0.833, 0.688, 0.860, 0.333, 0.943, 1.000, 0.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 4 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: tabs (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 66% | The component is small enough to read in one sitting. | The component is 504 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkTabGroup
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkTabGroup](spark-sparktabgroup.md) | — | 77.1 |

## How it compares

```mermaid
quadrantChart
    title TabGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkTabGroup: [0.82, 0.50]
    DismissibleNavigationDrawer: [0.74, 0.66]
    ModalNavigationDrawer: [0.68, 0.66]
    SnackbarHost: [0.39, 0.76]
    DismissibleDrawerSheet +4 tied: [0.34, 0.62]
    PermanentDrawerSheet: [0.17, 0.90]
    Horizontal: [0.09, 0.63]
    CenterAlignedTopAppBar +1 tied: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.11 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.12 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.14 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.14 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.16 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.16 | 1 | [Horizontal](spark-horizontal.md) |
| 0.16 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.18 | 1 | [Vertical](spark-vertical.md) |
| 0.18 | 1 | [Illustration](spark-illustration.md) |
| 0.18 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.18 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.18 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.18 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.19 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.19 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.19 | 1 | [FileUploadPattern](spark-fileuploadpattern.md) |
| 0.20 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.20 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.20 | 1 | [Ai](spark-ai.md) |
| 0.20 | 1 | [SparkDismissibleNavigationDrawer](spark-sparkdismissiblenavigationdrawer.md) |
| 0.20 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.20 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.21 | 1 | [Badge](spark-badge.md) |
| 0.21 | 1 | [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) |
| 0.21 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.21 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.21 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.21 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroup.kt`
- Read on 2026-12-02
- Fingerprint `370ac8b4c085`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
