---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/PermanentDrawerSheet.kt:SparkPermanentDrawerSheet
name: SparkPermanentDrawerSheet
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 78.57
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - component-description
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:DismissibleDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalDrawerSheet.kt:ModalDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleDrawerSheet.kt:SparkDismissibleDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalDrawerSheet.kt:SparkModalDrawerSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/PermanentDrawerSheet.kt:PermanentDrawerSheet
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e2be380568bd
---

# SparkPermanentDrawerSheet

[← all components](../../README.md) · 78.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkPermanentDrawerSheet
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkPermanentDrawerSheet"]{1.000, 0.833, 0.375, 0.860, 0.333, 1.000, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, drawerShape, drawerContainerColor, drawerContentColor, drawerTonalElevation, windowInsets, content. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: content (slot). |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialPermanentDrawerSheet
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MaterialPermanentDrawerSheet | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PermanentDrawerSheet](spark-permanentdrawersheet.md) | 86.1 |

## Measures the same as

Rhodist measured this component as identical to 4 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [DismissibleDrawerSheet](spark-dismissibledrawersheet.md) | identical |
| [ModalDrawerSheet](spark-modaldrawersheet.md) | identical |
| [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md) | identical |
| [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SparkPermanentDrawerSheet
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkPermanentDrawerSheet +4 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    PermanentDrawerSheet: [0.82, 0.90]
    Illustration: [0.67, 0.78]
    Horizontal: [0.35, 0.58]
    Vertical: [0.35, 0.58]
    TabGroup: [0.21, 0.42]
    TooltipBox: [0.14, 0.73]
    SegmentedGauge +1 tied: [0.09, 0.25]
    ListItem +1 tied: [0.08, 0.73]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 4 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md) |
| 0.10 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.11 | 1 | [Illustration](spark-illustration.md) |
| 0.13 | 1 | [Horizontal](spark-horizontal.md) |
| 0.14 | 1 | [Vertical](spark-vertical.md) |
| 0.14 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.15 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.15 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.15 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.16 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.16 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.17 | 1 | [Badge](spark-badge.md) |
| 0.17 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.17 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.17 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.17 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.17 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.17 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.18 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.18 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.18 | 1 | [Ai](spark-ai.md) |
| 0.18 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.19 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.19 | 1 | [SparkTag](spark-sparktag.md) |
| 0.19 | 1 | [Outlined](spark-outlined.md) |
| 0.19 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.20 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.20 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.20 | 1 | [Surface](spark-core-surface.md) |
| 0.20 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.21 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/navigation/PermanentDrawerSheet.kt`
- Read on 2026-12-02
- Fingerprint `e2be380568bd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
