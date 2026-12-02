---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:TwoRowsTopAppBar
name: TwoRowsTopAppBar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 62.04
dimensions:
  accessibility: null
  api-design: 0.7833
  code-quality: 0.7708
  composition: 1
  dependencies: 1
  documentation: 0.5625
  i18n: 0
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0.86
  token-compliance: 0.25
  versioning: null
findings: 12
failing:
  - color-tokens
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - loading-state-handling
  - locale-aware-formatting
  - shadow-tokens
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:SingleRowTopAppBar
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt:BackdropScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/NavigationBar.kt:SparkNavigationBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:TopAppBarLayout
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:LargeTopAppBar
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dc38ee39f35e
---

# TwoRowsTopAppBar

[← all components](../../README.md) · 62.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TwoRowsTopAppBar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TwoRowsTopAppBar"]{0.250, 0.783, 0.563, 0.860, 0.333, 0.771, 1.000, 0.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 25%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 78% |
| Documentation | 0.10 | 70% | 4 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title, titleTextStyle, titleBottomPadding, smallTitle, smallTitleTextStyle, navigationIcon, actions, windowInsets, colors, maxHeight, pinnedHeight, scrollBehavior, modifier. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: title (slot), smallTitle (slot), navigationIcon (slot), actions (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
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

5 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SideEffect
Surface                2 styles
└─ Column
   ├─ TopAppBarLayout  1 styles
   └─ TopAppBarLayout  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SideEffect | — | _not audited_ |
| [TopAppBarLayout](spark-topappbarlayout.md) | — | 76.1 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [LargeTopAppBar](spark-largetopappbar.md) | 81.0 |
| [MediumTopAppBar](spark-mediumtopappbar.md) | 81.0 |

## How it compares

```mermaid
quadrantChart
    title TwoRowsTopAppBar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TwoRowsTopAppBar: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleRowTopAppBar: [0.82, 0.57]
    BackdropScaffold: [0.38, 0.13]
    SparkNavigationBar: [0.24, 0.50]
    TopAppBarLayout: [0.24, 0.77]
    LargeTopAppBar +1 tied: [0.17, 0.87]
    ListItem +1 tied: [0.10, 0.90]
    CenterAlignedTopAppBar +1 tied: [0.09, 0.87]
    ModalNavigationDrawer: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.14 | 1 | [SingleRowTopAppBar](spark-singlerowtopappbar.md) |
| 0.27 | 1 | [BackdropScaffold](spark-catalog-backdropscaffold.md) |
| 0.31 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.31 | 1 | [TopAppBarLayout](spark-topappbarlayout.md) |
| 0.33 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.35 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.35 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.35 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.35 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.35 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.35 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.36 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.36 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.36 | 1 | [FadeInFadeOutWithScale](spark-fadeinfadeoutwithscale.md) |
| 0.36 | 1 | [SparkTag](spark-sparktag.md) |
| 0.36 | 1 | [Scaffold](spark-scaffold.md) |
| 0.36 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.36 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.37 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.37 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.37 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.37 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.37 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.37 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.37 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.37 | 1 | [BackdropStack](spark-catalog-backdropstack.md) |
| 0.37 | 1 | [Popover](spark-popover.md) |
| 0.38 | 1 | [Ai](spark-ai.md) |
| 0.38 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt`
- Read on 2026-12-02
- Fingerprint `dc38ee39f35e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
