---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkToggleLabelledContainer.kt:SparkToggleLabelledContainer
name: SparkToggleLabelledContainer
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 80.02
dimensions:
  accessibility: null
  api-design: 0.8889
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 0.7
  versioning: null
findings: 8
failing:
  - component-description
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/tabbar/CatalogTabBar.kt:CatalogTabBar
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SparkSegmentedGauge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:HighlightElevated
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 033c40f5779a
---

# SparkToggleLabelledContainer

[← all components](../../README.md) · 80.0 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkToggleLabelledContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkToggleLabelledContainer"]{0.700, 0.889, 0.375, 0.892, 0.333, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 4 of 5 | 70% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: state, toggle, role, onClick, modifier, enabled, content. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: toggle (slot), content (slot). |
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
Row  3 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [RadioButtonLabelled](spark-radiobuttonlabelled.md) | 84.9 |
| [CheckboxLabelled](spark-checkboxlabelled.md) | 88.3 |
| [SwitchLabelled](spark-switchlabelled.md) | 89.5 |

## How it compares

```mermaid
quadrantChart
    title SparkToggleLabelledContainer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkToggleLabelledContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkBadge: [0.82, 0.40]
    CatalogTabBar: [0.74, 0.10]
    SparkBadgedBox: [0.42, 0.55]
    SparkSegmentedGauge: [0.41, 0.37]
    HighlightElevated +1 tied: [0.30, 0.35]
    BaseSparkTag: [0.29, 0.35]
    Elevated +1 tied: [0.14, 0.35]
    LabelledDivider: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.25 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.27 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.27 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.27 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.27 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.28 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.29 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.29 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.29 | 1 | [BackdropStack](spark-catalog-backdropstack.md) |
| 0.29 | 1 | [TabLayout](spark-tablayout.md) |
| 0.29 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.30 | 1 | [Outlined](spark-outlined.md) |
| 0.30 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.30 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.30 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.30 | 1 | [SelectionCardContainer](spark-selectioncardcontainer.md) |
| 0.31 | 1 | [Autofill](spark-core-autofill.md) |
| 0.31 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.31 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.31 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.31 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.31 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.31 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.31 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.31 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.31 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.32 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.32 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.32 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.32 | 1 | [NavigationBarItemLayout](spark-catalog-navigationbaritemlayout.md) |
| 0.32 | 1 | [Carousel.Slides](../leboncoin-spark-web/spark-ui-components-carousel-slides.md) |
| 0.32 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.32 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.32 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.32 | 2 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkToggleLabelledContainer.kt`
- Read on 2026-12-02
- Fingerprint `033c40f5779a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
