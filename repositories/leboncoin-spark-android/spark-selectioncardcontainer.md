---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkSelectionCard.kt:SelectionCardContainer
name: SelectionCardContainer
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 70.17
dimensions:
  accessibility: null
  api-design: 0.8571
  code-quality: 0.9539
  composition: 1
  dependencies: 1
  documentation: 0.4375
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.2857
  versioning: null
findings: 9
failing:
  - border-tokens
  - component-description
  - few-runtime-dependencies
  - input-documentation
  - input-naming
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:SparkSegmentedGauge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkToggleLabelledContainer.kt:SparkToggleLabelledContainer
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/menu/DropdownMenu.kt:SparkDropdownMenuItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tags/Tag.kt:BaseSparkTag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 40d7cf76ec9c
---

# SelectionCardContainer

[← all components](../../README.md) · 70.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SelectionCardContainer
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectionCardContainer"]{0.286, 0.857, 0.438, 0.860, 0.333, 0.954, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 29%, below threshold |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 3 of 7 | 44%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 95% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: scope, toggle, selected, style, enabled, error, layout, modifier, selectionModifier, content. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: toggle (slot), content (slot). |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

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

5 elements, nested 3 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface       2 styles
├─ Row        when layout is 'Horizontal'  ·  3 styles, 1 hardcoded
│  └─ Column
└─ Column     when layout is 'Vertical'  ·  3 styles, 1 hardcoded
   └─ Column  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.
- (~) **Column** — 1 hardcoded style value that could come from design tokens.
- (~) **Column** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkSelectionCard](spark-sparkselectioncard.md) | 81.6 |

## How it compares

```mermaid
quadrantChart
    title SelectionCardContainer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SelectionCardContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSegmentedGauge: [0.82, 0.53]
    SparkBadge: [0.82, 0.57]
    SparkToggleLabelledContainer: [0.73, 0.73]
    SparkDropdownMenuItem: [0.70, 0.53]
    BaseSparkTag: [0.58, 0.50]
    SnackBarContent: [0.35, 0.66]
    CatalogTabBar: [0.32, 0.10]
    TabLayout: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [SparkSegmentedGauge](spark-sparksegmentedgauge.md) |
| 0.30 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.30 | 1 | [SparkToggleLabelledContainer](spark-sparktogglelabelledcontainer.md) |
| 0.30 | 1 | [SparkDropdownMenuItem](spark-sparkdropdownmenuitem.md) |
| 0.31 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.32 | 1 | [SnackBarContent](spark-snackbarcontent.md) |
| 0.33 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.34 | 1 | [TabLayout](spark-tablayout.md) |
| 0.34 | 1 | [SparkBadgedBox](spark-sparkbadgedbox.md) |
| 0.34 | 2 | [HighlightElevated](spark-highlightelevated.md), [HighlightFlat](spark-highlightflat.md) |
| 0.35 | 1 | [SupportingText](spark-supportingtext.md) |
| 0.35 | 1 | [LabelledDivider](spark-labelleddivider.md) |
| 0.35 | 4 | [SparkHStack](../leboncoin-spark-ios/sparkcommon-sparkhstack.md), [SparkLazyHStack](../leboncoin-spark-ios/sparkcommon-sparklazyhstack.md), [SparkLazyVStack](../leboncoin-spark-ios/sparkcommon-sparklazyvstack.md), [SparkVStack](../leboncoin-spark-ios/sparkcommon-sparkvstack.md) |
| 0.35 | 1 | [SparkTextFieldLayout](spark-sparktextfieldlayout.md) |
| 0.35 | 1 | [PreviewWrapper](spark-core-previewwrapper.md) |
| 0.35 | 2 | [Elevated](spark-elevated.md), [Flat](spark-flat.md) |
| 0.35 | 1 | [HighlightOutlined](spark-highlightoutlined.md) |
| 0.36 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.36 | 1 | [SparkNavigationBar](spark-sparknavigationbar.md) |
| 0.36 | 1 | [AnimatedNullableVisibility](spark-catalog-animatednullablevisibility.md) |
| 0.36 | 1 | [Outlined](spark-outlined.md) |
| 0.36 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.36 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.36 | 1 | [TopAppBarLayout](spark-topappbarlayout.md) |
| 0.36 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.36 | 1 | [ScenarioShowcase](catalog-scenarioshowcase.md) |
| 0.37 | 1 | [StepperFormScaffold](spark-stepperformscaffold.md) |
| 0.37 | 1 | [SparkAvatarUser](spark-sparkavataruser.md) |
| 0.37 | 2 | [SparkOptionalHStack](../leboncoin-spark-ios/sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](../leboncoin-spark-ios/sparkcommon-sparkoptionalvstack.md) |
| 0.37 | 1 | [SparkAdaptiveStack](../leboncoin-spark-ios/sparkcommon-sparkadaptivestack.md) |
| 0.37 | 1 | [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) |
| 0.37 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.37 | 1 | [ButtonGroupLayout](spark-catalog-buttongrouplayout.md) |
| 0.37 | 1 | [ReversibleHStack](../leboncoin-spark-ios/sparkcommon-reversiblehstack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/SparkSelectionCard.kt`
- Read on 2026-12-02
- Fingerprint `40d7cf76ec9c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
