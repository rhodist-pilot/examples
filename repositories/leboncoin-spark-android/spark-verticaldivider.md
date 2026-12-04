---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:VerticalDivider
name: VerticalDivider
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 74.24
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.9406
  composition: 1
  dependencies: 1
  documentation: 0.625
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.5309
  versioning: 1
findings: 9
failing:
  - component-description
  - few-runtime-dependencies
  - input-naming
  - rtl-layout-awareness
  - spacing-tokens
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:HorizontalDivider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tags/Tag.kt:Ai
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SegmentedGauge
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 2182e3faca6c
---

# VerticalDivider

[← all components](../../README.md) · 74.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title VerticalDivider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["VerticalDivider"]{0.531, 0.833, 0.625, 0.860, 0.333, 0.941, 1.000, 0.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 4 | 53%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: label (slot). |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
MaterialVerticalDivider     when label is not provided  ·  2 styles
LabelledDivider             when label is provided  ·  1 styles
├─ MaterialVerticalDivider  1 styles
├─ Box                      2 styles, 2 hardcoded
└─ MaterialVerticalDivider  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 2 hardcoded style values that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [LabelledDivider](spark-labelleddivider.md) | — | 78.3 |
| MaterialVerticalDivider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [HorizontalDivider](spark-horizontaldivider.md) | identical |

## How it compares

```mermaid
quadrantChart
    title VerticalDivider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    VerticalDivider +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Ai: [0.82, 0.71]
    SparkBadge: [0.81, 0.54]
    CatalogTabBar: [0.59, 0.10]
    SegmentedGauge +1 tied: [0.54, 0.73]
    TagFilled +2 tied: [0.49, 0.70]
    SparkNavigationRail: [0.41, 0.64]
    SparkTag: [0.37, 0.60]
    SparkNavigationBar: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [HorizontalDivider](spark-horizontaldivider.md) |
| 0.25 | 1 | [Ai](spark-ai.md) |
| 0.25 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.26 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.26 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.26 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.26 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.26 | 1 | [SparkTag](spark-sparktag.md) |
| 0.27 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.28 | 1 | [RatingStar](spark-ratingstar.md) |
| 0.28 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.28 | 1 | [CardHeading](spark-cardheading.md) |
| 0.28 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.28 | 1 | [IconView](../leboncoin-spark-ios/sparkcomponenticon-iconview.md) |
| 0.29 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |
| 0.29 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.29 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.29 | 1 | [SnackbarHost](spark-snackbarhost.md) |
| 0.29 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.29 | 1 | [Scaffold](spark-scaffold.md) |
| 0.29 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.29 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.29 | 1 | [PreviewTheme](spark-catalog-previewtheme.md) |
| 0.29 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.30 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.30 | 1 | [DragHandle](spark-draghandle.md) |
| 0.30 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.30 | 1 | [SpinnerUIView](../leboncoin-spark-ios/spark-spinneruiview.md) |
| 0.30 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.30 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.30 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.30 | 3 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt`
- Read on 2026-12-04
- Fingerprint `2182e3faca6c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
