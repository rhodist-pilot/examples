---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt:SparkModalBottomSheet
name: SparkModalBottomSheet
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 63.49
dimensions:
  accessibility: 0.3333
  api-design: 0.8583
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7443
  i18n: 0
  performance: 0.3334
  resilience: 0.4
  security: 1
  testing: 0.8923
  token-compliance: 0.1818
  versioning: null
findings: 14
failing:
  - border-tokens
  - color-tokens
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - focus-management
  - input-naming
  - loading-state-handling
  - pluralization
  - rtl-layout-awareness
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/scaffold/BottomSheetScaffold.kt:BottomSheetScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt:BottomSheet
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/scaffold/Scaffold.kt:Scaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/AlertDialog.kt:AlertDialog
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/dialog/ModalScaffold.kt:PhonePortraitModalScaffold
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b407ee2f9e3f
---

# SparkModalBottomSheet

[← all components](../../README.md) · 63.5 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkModalBottomSheet
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkModalBottomSheet"]{0.333, 0.182, 0.858, 0.744, 0.892, 0.333, 1.000, 1.000, 0.000, 0.400, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 0 of 1 · 1 could not be checked | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 86% |
| Documentation | 0.10 | 70% | 5 of 7 | 74% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 1 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 25% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: dragHandle (slot), contentWindowInsets (slot), content (slot). |
| Focus management | Accessibility | 33% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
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

4 elements, nested 3 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ModalBottomSheet  3 styles
└─ Box
   ├─ Column      1 styles
   └─ Box         when dragHandle is provided  ·  2 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [BottomSheet](spark-bottomsheet.md) | 80.7 |

## How it compares

```mermaid
quadrantChart
    title SparkModalBottomSheet
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkModalBottomSheet: [0.93, 0.50] radius: 8, color: #1a7f37
    BottomSheetScaffold: [0.82, 0.65]
    BottomSheet: [0.81, 0.90]
    Scaffold: [0.57, 0.52]
    AlertDialog: [0.56, 0.68]
    PhonePortraitModalScaffold: [0.49, 0.76]
    DialogScaffold: [0.24, 0.58]
    PhoneLandscapeModalScaffold: [0.21, 0.59]
    SparkAlertDialog: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [BottomSheetScaffold](spark-bottomsheetscaffold.md) |
| 0.32 | 1 | [BottomSheet](spark-bottomsheet.md) |
| 0.34 | 1 | [Scaffold](spark-scaffold.md) |
| 0.34 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.34 | 1 | [PhonePortraitModalScaffold](spark-phoneportraitmodalscaffold.md) |
| 0.36 | 1 | [DialogScaffold](spark-dialogscaffold.md) |
| 0.36 | 1 | [PhoneLandscapeModalScaffold](spark-phonelandscapemodalscaffold.md) |
| 0.37 | 1 | [SparkAlertDialog](spark-sparkalertdialog.md) |
| 0.37 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.38 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.38 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.38 | 1 | [Popover](spark-popover.md) |
| 0.39 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.39 | 1 | [BackdropScaffold](spark-catalog-backdropscaffold.md) |
| 0.39 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.39 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.40 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.40 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.40 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.40 | 1 | [SingleRowTopAppBar](spark-singlerowtopappbar.md) |
| 0.40 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.40 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.41 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.41 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.41 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.41 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.41 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.41 | 1 | [SparkTag](spark-sparktag.md) |
| 0.41 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.41 | 1 | [Outlined](spark-outlined.md) |
| 0.41 | 1 | [BottomAppBar](spark-bottomappbar.md) |
| 0.41 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.41 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/BottomSheet.kt`
- Read on 2026-12-02
- Fingerprint `b407ee2f9e3f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
