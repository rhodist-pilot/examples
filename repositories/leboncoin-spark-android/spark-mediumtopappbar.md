---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:MediumTopAppBar
name: MediumTopAppBar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 81.03
dimensions:
  accessibility: null
  api-design: 0.7917
  code-quality: 0.7708
  composition: 1
  dependencies: 1
  documentation: 0.625
  i18n: null
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - error-containment
  - few-runtime-dependencies
  - input-naming
  - loading-state-handling
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:LargeTopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:CenterAlignedTopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:TopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalNavigationDrawer.kt:ModalNavigationDrawer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/DismissibleNavigationDrawer.kt:DismissibleNavigationDrawer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e6dead3066ca
---

# MediumTopAppBar

[← all components](../../README.md) · 81.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title MediumTopAppBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["MediumTopAppBar"]{1.000, 0.792, 0.625, 0.860, 0.333, 0.771, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 79% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), navigationIcon (slot), actions (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1107 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TwoRowsTopAppBar
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TwoRowsTopAppBar](spark-tworowstopappbar.md) | — | 62.0 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [LargeTopAppBar](spark-largetopappbar.md) | identical |

## How it compares

```mermaid
quadrantChart
    title MediumTopAppBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MediumTopAppBar +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    CenterAlignedTopAppBar +1 tied: [0.82, 0.50]
    ModalNavigationDrawer: [0.60, 0.48]
    DismissibleNavigationDrawer: [0.52, 0.48]
    TabGroup: [0.20, 0.26]
    TooltipBox: [0.14, 0.61]
    SnackbarHost: [0.12, 0.61]
    PermanentDrawerSheet: [0.10, 0.80]
    NavigationRail: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [LargeTopAppBar](spark-largetopappbar.md) |
| 0.12 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.15 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.16 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.20 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.21 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.22 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.22 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.22 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.22 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.22 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.22 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.23 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.23 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.23 | 1 | [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) |
| 0.23 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.23 | 1 | [SparkTabGroup](spark-sparktabgroup.md) |
| 0.23 | 1 | [SparkDismissibleNavigationDrawer](spark-sparkdismissiblenavigationdrawer.md) |
| 0.24 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.24 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.24 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.25 | 1 | [Vertical](spark-vertical.md) |
| 0.25 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.25 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.25 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.25 | 1 | [FileUploadPattern](spark-fileuploadpattern.md) |
| 0.25 | 1 | [SparkTag](spark-sparktag.md) |
| 0.25 | 1 | [AnimatedNullableVisibility](spark-catalog-animatednullablevisibility.md) |
| 0.26 | 1 | [BottomAppBar](spark-bottomappbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt`
- Read on 2026-12-02
- Fingerprint `e6dead3066ca`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
