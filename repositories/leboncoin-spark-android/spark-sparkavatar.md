---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/Avatar.kt:SparkAvatar
name: SparkAvatar
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 73.34
dimensions:
  accessibility: null
  api-design: 0.8055
  code-quality: 0.8283
  composition: 1
  dependencies: 1
  documentation: 0.5
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.5
  versioning: null
findings: 8
failing:
  - border-tokens
  - component-description
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - small-files
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarUser.kt:SparkAvatarUser
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tags/Tag.kt:BaseSparkTag
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/BadgedBox.kt:SparkBadgedBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt:SparkAvatarCompany
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1a4213b3900c
---

# SparkAvatar

[← all components](../../README.md) · 73.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkAvatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SparkAvatar"]{0.500, 0.805, 0.500, 0.860, 0.333, 0.828, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 50%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 81% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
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
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: shape, addonPlacement, placeholder, modifier, transform, size, contentScale, fillParentSize, model, addon. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: placeholder (slot), addon (slot). |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| File size | Code Quality | 35% | The component is small enough to read in one sitting. | The component is 693 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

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

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Layout
└─ SparkImage  2 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **SparkImage** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkImage](spark-sparkimage.md) | — | 78.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkAvatarCompany](spark-sparkavatarcompany.md) | 83.5 |
| [SparkAvatarUser](spark-sparkavataruser.md) | 83.5 |
| [SparkUserAvatar](spark-sparkuseravatar.md) | 83.7 |

## How it compares

```mermaid
quadrantChart
    title SparkAvatar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAvatarUser: [0.82, 0.89]
    BaseSparkTag: [0.53, 0.37]
    SparkBadge: [0.53, 0.49]
    SparkBadgedBox: [0.44, 0.89]
    SparkAvatarCompany: [0.41, 0.89]
    DemoContainer: [0.23, 0.14]
    SparkUserAvatar: [0.16, 0.90]
    SparkToggleLabelledContainer: [0.08, 0.76]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.31 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.31 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.31 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.31 | 1 | [SparkAvatarCompany](spark-sparkavatarcompany.md) |
| 0.32 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.32 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.33 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.33 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |
| 0.33 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.33 | 1 | [OutlinedCard](spark-outlinedcard.md) |
| 0.33 | 1 | [Card](spark-main-kotlin-com-adevinta-spark-components-card-card-9adf4dc7-card.md) |
| 0.34 | 1 | [ElevatedCard](spark-elevatedcard.md) |
| 0.34 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.34 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.35 | 2 | [HorizontalDivider](spark-horizontaldivider.md), [VerticalDivider](spark-verticaldivider.md) |
| 0.35 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.35 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.35 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.35 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.35 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.35 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.36 | 1 | [PurePanel](../ant-design-ant-design/antd-components-notification-purepanel-purepanel.md) |
| 0.36 | 1 | [BackdropStack](spark-catalog-backdropstack.md) |
| 0.36 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.36 | 1 | [Outlined](spark-outlined.md) |
| 0.36 | 1 | [SlotArea](spark-core-slotarea.md) |
| 0.36 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.36 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.36 | 1 | [SparkTag](spark-sparktag.md) |
| 0.37 | 2 | [ListItem](spark-listitem.md), [SparkListItem](spark-sparklistitem.md) |
| 0.37 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.37 | 1 | [BackLayerTransition](spark-catalog-backlayertransition.md) |
| 0.37 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.37 | 2 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/image/Avatar.kt`
- Read on 2026-12-02
- Fingerprint `1a4213b3900c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
