---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/popover/Popover.kt:Popover
name: Popover
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 77.61
dimensions:
  accessibility: 1
  api-design: 0.8571
  code-quality: 0.9947
  composition: 1
  dependencies: 1
  documentation: 0.7292
  i18n: 0.3333
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0.8923
  token-compliance: 0.5625
  versioning: null
findings: 11
failing:
  - color-tokens
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - loading-state-handling
  - rtl-layout-awareness
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/Backdrop.kt:BackdropScaffold
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/drawer/ModalNavigationDrawer.kt:ModalNavigationDrawer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightElevated
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightFlat
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8afc75040c1b
---

# Popover

[← all components](../../README.md) · 77.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Popover
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Popover"]{1.000, 0.563, 0.857, 0.729, 0.892, 0.333, 0.995, 1.000, 0.333, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 5 of 7 | 56%, below threshold |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 4 of 7 | 73% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 33%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: popover (slot), content (slot). |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Right-to-left layout | Internationalization | 33% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input documentation | Documentation | 67% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, positionProvider, intent. |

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

5 elements, nested 4 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TooltipBox
└─ Surface                4 styles
   └─ Row
      ├─ Box              1 styles
      └─ IconButtonGhost  when isDismissButtonEnabled is true  ·  clickable  ·  2 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **IconButtonGhost** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [IconButtonGhost](spark-iconbuttonghost.md) | — | 92.2 |
| [TooltipBox](spark-tooltipbox.md) | — | 82.8 |

## How it compares

```mermaid
quadrantChart
    title Popover
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Popover: [0.93, 0.50] radius: 8, color: #1a7f37
    BackdropScaffold: [0.82, 0.10]
    SparkBadge: [0.36, 0.45]
    ModalNavigationDrawer: [0.28, 0.54]
    HighlightElevated +1 tied: [0.22, 0.41]
    DismissibleNavigationDrawer: [0.15, 0.54]
    BaseSparkTag: [0.10, 0.41]
    HighlightOutlined: [0.10, 0.36]
    SparkCard: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [BackdropScaffold](spark-catalog-backdropscaffold.md) |
| 0.31 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.31 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.32 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.32 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.32 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.32 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.32 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.33 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.33 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.33 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.33 | 1 | [Outlined](spark-outlined.md) |
| 0.33 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.33 | 1 | [Scaffold](spark-scaffold.md) |
| 0.33 | 1 | [SingleRowTopAppBar](spark-singlerowtopappbar.md) |
| 0.34 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.34 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.34 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.34 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.34 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.34 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.34 | 1 | [Surface](spark-core-surface.md) |
| 0.35 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.35 | 1 | [SparkModalNavigationDrawer](spark-sparkmodalnavigationdrawer.md) |
| 0.35 | 1 | [Ai](spark-ai.md) |
| 0.35 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.35 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.35 | 2 | [LargeTopAppBar](spark-largetopappbar.md), [MediumTopAppBar](spark-mediumtopappbar.md) |
| 0.35 | 1 | [SparkTag](spark-sparktag.md) |
| 0.35 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.36 | 1 | [ExtendedFloatingActionButton](spark-extendedfloatingactionbutton.md) |
| 0.36 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/popover/Popover.kt`
- Read on 2026-12-02
- Fingerprint `8afc75040c1b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
