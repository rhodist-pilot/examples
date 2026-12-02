---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightOutlined
name: HighlightOutlined
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 65.7
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.7333
  composition: 1
  dependencies: 1
  documentation: 0.7143
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.2857
  versioning: null
findings: 10
failing:
  - border-tokens
  - component-description
  - few-runtime-dependencies
  - input-naming
  - locale-aware-formatting
  - simple-functions
  - small-files
  - spacing-tokens
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:Outlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightElevated
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightFlat
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:Elevated
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:Flat
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e49a7136d219
---

# HighlightOutlined

[← all components](../../README.md) · 65.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title HighlightOutlined
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["HighlightOutlined"]{0.286, 0.833, 0.714, 0.860, 0.333, 0.733, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 29%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 71% |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 73% |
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
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: heading (slot), content (slot). |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1606 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkCard  2 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkCard | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title HighlightOutlined
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    HighlightOutlined: [0.93, 0.50] radius: 8, color: #1a7f37
    Outlined: [0.82, 0.50]
    HighlightElevated +1 tied: [0.78, 0.59]
    Elevated +1 tied: [0.58, 0.59]
    OutlinedCard: [0.28, 0.70]
    Card: [0.26, 0.73]
    ElevatedCard: [0.25, 0.70]
    ListItem +1 tied: [0.15, 0.90]
    DismissibleDrawerSheet +4 tied: [0.08, 0.83]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [Outlined](spark-outlined.md) |
| 0.08 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.12 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.17 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.17 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.17 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.19 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.20 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.22 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.22 | 1 | [Vertical](spark-vertical.md) |
| 0.23 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.23 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.23 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.23 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.23 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.24 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.24 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.24 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.24 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.24 | 1 | [Horizontal](spark-horizontal.md) |
| 0.24 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.24 | 1 | [Illustration](spark-illustration.md) |
| 0.25 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.25 | 1 | [SparkTag](spark-sparktag.md) |
| 0.25 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.25 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.25 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.25 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt`
- Read on 2026-12-02
- Fingerprint `e49a7136d219`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
