---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:PhoneLandscapeModalScaffold
name: PhoneLandscapeModalScaffold
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 67.19
dimensions:
  accessibility: 0.3333
  api-design: 0.7655
  code-quality: 0.89
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: 0.3
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.59
  versioning: null
findings: 13
failing:
  - component-description
  - few-runtime-dependencies
  - few-todos
  - focus-management
  - input-documentation
  - input-naming
  - locale-aware-formatting
  - small-files
  - spacing-tokens
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:PhonePortraitModalScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:DialogScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/scaffold/BottomSheetScaffold.kt:BottomSheetScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt:SparkModalBottomSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:ModalScaffold
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ab266d6dc0e7
---

# PhoneLandscapeModalScaffold

[← all components](../../README.md) · 67.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title PhoneLandscapeModalScaffold
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PhoneLandscapeModalScaffold"]{0.333, 0.590, 0.765, 0.375, 0.892, 0.333, 0.890, 1.000, 0.300, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 · 1 could not be checked | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 3 of 5 | 59%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 77% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 30%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose, properties, contentPadding, snackbarHost, modifier, illustration, mainButton, supportButton, title, actions, contentWindowInsets, inEdgeToEdge, content. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 14% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: snackbarHost (slot), mainButton (slot), supportButton (slot), title (slot), actions (slot), content (slot). |
| Theme compatibility | Design Token Compliance | 20% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Focus management | Accessibility | 33% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| File size | Code Quality | 64% | The component is small enough to read in one sitting. | The component is 516 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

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

9 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Dialog
├─ SetUpEdgeToEdgeDialog  when inEdgeToEdge is true
└─ Scaffold               2 styles
   ├─ Row                 4 styles, 1 hardcoded
   │  └─ Box              1 styles
   ├─ BottomAppBar
   │  └─ Row              6 styles, 4 hardcoded
   └─ TopAppBar
      └─ CloseIconButton
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.
- (~) **Row** — 4 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CloseIconButton | — | _not audited_ |
| [SetUpEdgeToEdgeDialog](spark-setupedgetoedgedialog.md) | — | 76.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ModalScaffold](spark-modalscaffold.md) | 78.0 |

## How it compares

```mermaid
quadrantChart
    title PhoneLandscapeModalScaffold
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PhoneLandscapeModalScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    PhonePortraitModalScaffold: [0.82, 0.73]
    DialogScaffold: [0.69, 0.49]
    BottomSheetScaffold: [0.38, 0.59]
    SparkModalBottomSheet: [0.30, 0.38]
    ModalScaffold: [0.17, 0.84]
    SparkNavigationBar: [0.09, 0.34]
    SparkToggleLabelledContainer: [0.09, 0.90]
    SnackBarContent: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) |
| 0.24 | 1 | [DialogScaffold](spark-dialogscaffold.md) |
| 0.33 | 1 | [BottomSheetScaffold](spark-bottomsheetscaffold.md) |
| 0.36 | 1 | [SparkModalBottomSheet](spark-sparkmodalbottomsheet.md) |
| 0.40 | 1 | [ModalScaffold](spark-modalscaffold.md) |
| 0.42 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.42 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.43 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.43 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.43 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.43 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.43 | 1 | [Scaffold](spark-scaffold.md) |
| 0.43 | 1 | [BottomBarPortrait](spark-bottombarportrait.md) |
| 0.43 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.43 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.44 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.44 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.44 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.44 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.44 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.44 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.44 | 1 | [SparkTextFieldLayout](spark-sparktextfieldlayout.md) |
| 0.44 | 1 | [Outlined](spark-outlined.md) |
| 0.45 | 1 | [TopAppBarLayout](spark-topappbarlayout.md) |
| 0.45 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.45 | 1 | [Surface](spark-core-surface.md) |
| 0.45 | 1 | [TabLayout](spark-tablayout.md) |
| 0.45 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.45 | 1 | [Popover](spark-popover.md) |
| 0.45 | 1 | [BackdropScaffold](spark-catalog-backdropscaffold.md) |
| 0.45 | 1 | [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) |
| 0.45 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.45 | 1 | [TwoRowsTopAppBar](spark-tworowstopappbar.md) |
| 0.45 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.45 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.46 | 1 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt`
- Read on 2026-12-02
- Fingerprint `ab266d6dc0e7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
