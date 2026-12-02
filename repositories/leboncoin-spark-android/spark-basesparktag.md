---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tags/Tag.kt:BaseSparkTag
name: BaseSparkTag
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 69.97
dimensions:
  accessibility: null
  api-design: 0.7917
  code-quality: 0.8333
  composition: 1
  dependencies: 1
  documentation: 0.75
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.1818
  versioning: null
findings: 9
failing:
  - border-tokens
  - color-tokens
  - component-description
  - few-runtime-dependencies
  - input-naming
  - small-files
  - spacing-tokens
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:SparkCard
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/appbar/NavigationBar.kt:SparkNavigationBar
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 417be28e0f7b
---

# BaseSparkTag

[← all components](../../README.md) · 70.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title BaseSparkTag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["BaseSparkTag"]{0.182, 0.792, 0.750, 0.860, 0.333, 0.833, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 79% |
| Documentation | 0.10 | 70% | 5 of 7 | 75% |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leadingContent (slot), content (slot). |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1130 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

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

5 elements, nested 5 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface                               3 styles
└─ ProvideTextStyle
   └─ Row                             2 styles, 1 hardcoded
      └─ AnimatedVisibility
         └─ CompositionLocalProvider
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| AnimatedVisibility | — | _not audited_ |
| CompositionLocalProvider | — | _not audited_ |
| ProvideTextStyle | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkTag](spark-sparktag.md) | 69.2 |
| [Ai](spark-ai.md) | 86.0 |

## How it compares

```mermaid
quadrantChart
    title BaseSparkTag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    BaseSparkTag: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkBadge: [0.82, 0.57]
    SparkCard: [0.48, 0.42]
    SparkNavigationBar: [0.26, 0.32]
    CatalogTabBar: [0.14, 0.10]
    DragHandle: [0.11, 0.49]
    HighlightElevated +1 tied: [0.10, 0.49]
    Elevated +1 tied: [0.10, 0.49]
    SparkBadgedBox: [0.08, 0.82]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.12 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.18 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.23 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.25 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.26 | 1 | [DragHandle](spark-draghandle.md) |
| 0.26 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.26 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.26 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.26 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.27 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.27 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.27 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.27 | 1 | [SparkTag](spark-sparktag.md) |
| 0.27 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.27 | 1 | [CardHeading](spark-cardheading.md) |
| 0.27 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.27 | 1 | [Outlined](spark-outlined.md) |
| 0.27 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.27 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.28 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.28 | 1 | [Ai](spark-ai.md) |
| 0.28 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.28 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.28 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.29 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.29 | 1 | [PreviewWrapper](spark-core-previewwrapper.md) |
| 0.29 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.29 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.29 | 1 | [Scaffold](spark-scaffold.md) |
| 0.30 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.30 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.30 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.31 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.31 | 1 | [SparkAvatar](spark-sparkavatar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/tags/Tag.kt`
- Read on 2026-12-02
- Fingerprint `417be28e0f7b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
