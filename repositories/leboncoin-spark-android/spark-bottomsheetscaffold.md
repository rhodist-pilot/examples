---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/scaffold/BottomSheetScaffold.kt:BottomSheetScaffold
name: BottomSheetScaffold
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 69.99
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7569
  i18n: 0
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0.86
  token-compliance: 0.4
  versioning: null
findings: 11
failing:
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-naming
  - locale-aware-formatting
  - pluralization
  - rtl-layout-awareness
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/scaffold/Scaffold.kt:Scaffold
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt:SparkModalBottomSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt:SparkDropdownMenuItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a3a67e50a8d4
---

# BottomSheetScaffold

[← all components](../../README.md) · 70.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title BottomSheetScaffold
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["BottomSheetScaffold"]{0.400, 0.833, 0.757, 0.860, 0.333, 1.000, 1.000, 0.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 5 of 7 | 76% |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 3 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: sheetContent (slot), sheetDragHandle (slot), topBar (slot), snackbarHost (slot), content (slot). |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 1 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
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

5 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BottomSheetScaffold
└─ Box
   ├─ Box            1 styles
   └─ Box            when sheetDragHandle is provided  ·  2 styles
      └─ DragHandle
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [DragHandle](spark-draghandle.md) | — | 69.6 |

## How it compares

```mermaid
quadrantChart
    title BottomSheetScaffold
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BottomSheetScaffold: [0.93, 0.50] radius: 8, color: #1a7f37
    Scaffold: [0.82, 0.37]
    CatalogTabBar: [0.48, 0.10]
    SparkBadgedBox: [0.40, 0.81]
    SparkModalBottomSheet: [0.26, 0.35]
    SparkDropdownMenuItem: [0.22, 0.53]
    ReversibleHStack: [0.14, 0.48]
    ListItem +1 tied: [0.10, 0.80]
    HighlightOutlined: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Scaffold](spark-scaffold.md) |
| 0.31 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.32 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.32 | 1 | [SparkModalBottomSheet](spark-sparkmodalbottomsheet.md) |
| 0.32 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.33 | 1 | [ReversibleHStack](../leboncoin-spark-ios/sparkcommon-reversiblehstack.md) |
| 0.33 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.33 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.33 | 1 | [PreviewTheme · spark-catalog](spark-catalog-previewtheme.md) |
| 0.33 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.33 | 1 | [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) |
| 0.33 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.34 | 1 | [TabLayout](spark-tablayout.md) |
| 0.34 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.34 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.34 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.34 | 1 | [Outlined](spark-outlined.md) |
| 0.34 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.34 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.34 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.34 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.34 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.35 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.35 | 1 | [DialogScaffold](spark-dialogscaffold.md) |
| 0.35 | 1 | [NDialog](../tusen-ai-naive-ui/naive-ui-ndialog.md) |
| 0.35 | 1 | [Surface](spark-core-surface.md) |
| 0.35 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.35 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.35 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.35 | 1 | [PreviewTheme · spark-core](spark-core-previewtheme.md) |
| 0.35 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.36 | 1 | [Elevated](spark-elevated.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/scaffold/BottomSheetScaffold.kt`
- Read on 2026-12-02
- Fingerprint `a3a67e50a8d4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
