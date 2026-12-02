---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt:BackdropScaffold
name: BackdropScaffold
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 42.91
dimensions:
  accessibility: null
  api-design: 0.7429
  code-quality: 0.7722
  composition: 1
  dependencies: 1
  documentation: 0.3571
  i18n: 0
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 0.2
  versioning: null
findings: 17
failing:
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-naming
  - loading-state-handling
  - locale-aware-formatting
  - no-dead-code
  - shadow-tokens
  - small-files
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:TwoRowsTopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/popover/Popover.kt:Popover
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:SingleRowTopAppBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/TopAppBar.kt:TopAppBarLayout
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/NavigationBar.kt:SparkNavigationBar
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e51bddad536b
---

# BackdropScaffold

[← all components](../../README.md) · 42.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title BackdropScaffold
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["BackdropScaffold"]{0.200, 0.743, 0.357, 0.000, 0.333, 0.772, 1.000, 0.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 20%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 74% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 77% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: appBar (slot), backLayerContent (slot), frontLayerContent (slot), snackbarHost (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| File size | Code Quality | 43% | The component is small enough to read in one sitting. | The component is 640 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Dead code | Code Quality | 60% | The component holds no code that can never run or is never used. | Remove the 2 piece(s) of dead code — statements that can never run, and private declarations nothing uses. |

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

7 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SideEffect
Surface            2 styles
└─ BackdropStack   1 styles
   ├─ Surface      4 styles
   │  └─ Box
   │     └─ Scrim  1 styles
   └─ Box          1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BackdropStack](spark-catalog-backdropstack.md) | — | 58.6 |
| [Scrim](spark-catalog-scrim.md) | — | 53.1 |
| SideEffect | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title BackdropScaffold
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BackdropScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    TwoRowsTopAppBar: [0.82, 0.69]
    Popover: [0.72, 0.84]
    SingleRowTopAppBar: [0.59, 0.73]
    TopAppBarLayout: [0.42, 0.83]
    SparkNavigationBar: [0.26, 0.69]
    Scaffold: [0.25, 0.71]
    SparkAvatarUser: [0.15, 0.90]
    ModalNavigationDrawer: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [TwoRowsTopAppBar](spark-tworowstopappbar.md) |
| 0.28 | 1 | [Popover](spark-popover.md) |
| 0.30 | 1 | [SingleRowTopAppBar](spark-singlerowtopappbar.md) |
| 0.32 | 1 | [TopAppBarLayout](spark-topappbarlayout.md) |
| 0.34 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.34 | 1 | [Scaffold](spark-scaffold.md) |
| 0.35 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.36 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.36 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.36 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.36 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.36 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.37 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.37 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.37 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.37 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.37 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.37 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.37 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.37 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.37 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.37 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.38 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.38 | 1 | [SparkTag](spark-sparktag.md) |
| 0.38 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.39 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.39 | 1 | [Ai](spark-ai.md) |
| 0.39 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.39 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt`
- Read on 2026-12-02
- Fingerprint `e51bddad536b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
