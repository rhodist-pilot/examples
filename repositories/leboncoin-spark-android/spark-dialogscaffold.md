---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:DialogScaffold
name: DialogScaffold
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 66.75
dimensions:
  accessibility: 0.3333
  api-design: 0.8572
  code-quality: 0.89
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: 0.5
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.4111
  versioning: null
findings: 13
failing:
  - component-description
  - few-runtime-dependencies
  - few-todos
  - focus-management
  - input-documentation
  - input-naming
  - shadow-tokens
  - small-files
  - spacing-tokens
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:PhoneLandscapeModalScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:PhonePortraitModalScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/scaffold/BottomSheetScaffold.kt:BottomSheetScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt:SparkModalBottomSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:ModalScaffold
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 92634478bc64
---

# DialogScaffold

[← all components](../../README.md) · 66.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title DialogScaffold
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DialogScaffold"]{0.333, 0.411, 0.857, 0.375, 0.892, 0.333, 0.890, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 · 1 could not be checked | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 3 of 6 | 41%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 86% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 89% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onClose, contentPadding, snackbarHost, modifier, mainButton, supportButton, title, actions, content. |
| Shadow tokens | Design Token Compliance | 0% | Every shadow value that a design token could carry comes from one. | Replace hardcoded shadow values with elevation tokens so depth reads coherently across the system. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 14% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: snackbarHost (slot), mainButton (slot), supportButton (slot), title (slot), actions (slot), content (slot). |
| Theme compatibility | Design Token Compliance | 17% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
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

8 elements, nested 5 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Dialog
└─ Surface                   2 styles, 1 hardcoded
   └─ Column
      ├─ TopAppBar
      │  └─ CloseIconButton  when supportButton is not provided and mainButton is not provided
      ├─ Box
      └─ BottomAppBar
         └─ FlowRow          7 styles, 4 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Surface** — 1 hardcoded style value that could come from design tokens.
- (~) **FlowRow** — 4 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CloseIconButton | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ModalScaffold](spark-modalscaffold.md) | 78.0 |

## How it compares

```mermaid
quadrantChart
    title DialogScaffold
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DialogScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    PhoneLandscapeModalScaffold: [0.82, 0.52]
    PhonePortraitModalScaffold: [0.55, 0.78]
    BottomSheetScaffold: [0.30, 0.61]
    SparkModalBottomSheet: [0.26, 0.38]
    ModalScaffold: [0.16, 0.90]
    BottomBarPortrait: [0.09, 0.49]
    HighlightElevated +1 tied: [0.08, 0.60]
    BaseSparkTag: [0.08, 0.61]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) |
| 0.29 | 1 | [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) |
| 0.35 | 1 | [BottomSheetScaffold](spark-bottomsheetscaffold.md) |
| 0.36 | 1 | [SparkModalBottomSheet](spark-sparkmodalbottomsheet.md) |
| 0.38 | 1 | [ModalScaffold](spark-modalscaffold.md) |
| 0.39 | 1 | [BottomBarPortrait](spark-bottombarportrait.md) |
| 0.39 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.40 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.40 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.40 | 1 | [Popover](spark-popover.md) |
| 0.40 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.40 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.41 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.41 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.41 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.41 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.42 | 1 | [Outlined](spark-outlined.md) |
| 0.42 | 1 | [TabLayout](spark-tablayout.md) |
| 0.42 | 1 | [NavigationBar](spark-navigationbar.md) |
| 0.42 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.42 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.42 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.42 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.42 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.42 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.42 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.42 | 1 | [NDialog](../tusen-ai-naive-ui/naive-ui-ndialog.md) |
| 0.42 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.42 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.43 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.43 | 1 | [Scaffold](spark-scaffold.md) |
| 0.43 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.43 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.43 | 1 | [SparkDismissibleNavigationDrawer](spark-sparkdismissiblenavigationdrawer.md) |
| 0.43 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.43 | 1 | [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt`
- Read on 2026-12-02
- Fingerprint `92634478bc64`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
