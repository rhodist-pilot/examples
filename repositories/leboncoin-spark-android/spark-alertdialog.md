---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt:AlertDialog
name: AlertDialog
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 71.43
dimensions:
  accessibility: null
  api-design: 0.7945
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.625
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.25
  versioning: null
findings: 10
failing:
  - border-tokens
  - color-tokens
  - component-description
  - few-inputs
  - few-runtime-dependencies
  - input-naming
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt:SparkAlertDialog
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt:DropdownMenu
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRail.kt:SparkNavigationRail
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/list/ListItem.kt:ListItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 85a8cbb580a5
---

# AlertDialog

[← all components](../../README.md) · 71.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title AlertDialog
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AlertDialog"]{0.250, 0.794, 0.625, 0.892, 0.333, 1.000, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 79% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 17% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: confirmButton (slot), dismissButton (slot), icon (slot), title (slot), text (slot). |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkAlertDialog  2 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkAlertDialog](spark-sparkalertdialog.md) | — | 63.0 |

## How it compares

```mermaid
quadrantChart
    title AlertDialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AlertDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAlertDialog: [0.82, 0.20]
    DropdownMenu: [0.35, 0.75]
    SparkNavigationRail: [0.25, 0.49]
    HighlightOutlined: [0.21, 0.30]
    ListItem +1 tied: [0.16, 0.90]
    SegmentedGauge +1 tied: [0.09, 0.58]
    OutlinedCard: [0.09, 0.60]
    HighlightElevated +1 tied: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [SparkAlertDialog](spark-sparkalertdialog.md) |
| 0.23 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.25 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.25 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.26 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.27 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.27 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.27 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.27 | 1 | [Outlined](spark-outlined.md) |
| 0.27 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.28 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.28 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.28 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.28 | 1 | [SparkTag](spark-sparktag.md) |
| 0.28 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.28 | 1 | [Scaffold](spark-scaffold.md) |
| 0.29 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.29 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.29 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.29 | 1 | [Ai](spark-ai.md) |
| 0.29 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.29 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.30 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.30 | 1 | [Vertical](spark-vertical.md) |
| 0.30 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.31 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.31 | 1 | [Illustration](spark-illustration.md) |
| 0.31 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.31 | 1 | [Horizontal](spark-horizontal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt`
- Read on 2026-12-02
- Fingerprint `85a8cbb580a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
