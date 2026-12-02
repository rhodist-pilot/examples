---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Card
name: Card
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 91.28
dimensions:
  accessibility: 1
  api-design: 0.8229
  code-quality: 0.942
  composition: 1
  dependencies: 1
  documentation: 0.875
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-naming
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:IconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:FilledIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:FilledTonalIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconToggleButton.kt:OutlinedIconToggleButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Standalone
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: bd2b96877c83
---

# Card

[← all components](../../README.md) · 91.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Card
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Card"]{1.000, 1.000, 0.823, 0.875, 0.892, 0.333, 0.942, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 5 of 7 | 82% |
| Documentation | 0.10 | 70% | 5 of 7 | 88% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 94% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: toggle (slot), content (slot). |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| File size | Code Quality | 65% | The component is small enough to read in one sitting. | The component is 509 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage examples | Documentation | 67% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 2 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkSelectionCard  toggleableState="(dynamic)"  ·  disabled="(dynamic)"  ·  1 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkSelectionCard](spark-sparkselectioncard.md) | — | 81.6 |

## How it compares

```mermaid
quadrantChart
    title Card
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Card: [0.93, 0.50] radius: 8, color: #1a7f37
    IconToggleButton: [0.82, 0.28]
    FilledIconToggleButton +1 tied: [0.67, 0.28]
    OutlinedIconToggleButton: [0.66, 0.31]
    Standalone +1 tied: [0.47, 0.48]
    IconToggleButtonContrast +4 tied: [0.43, 0.48]
    SwitchLabelled: [0.38, 0.43]
    SparkRangeSlider: [0.13, 0.15]
    SparkSelectionCard: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.20 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.20 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.25 | 2 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.26 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.27 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.33 | 1 | [SparkRangeSlider](spark-sparkrangeslider.md) |
| 0.35 | 1 | [SparkSelectionCard](spark-sparkselectioncard.md) |
| 0.35 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.35 | 1 | [TextField](spark-textfield.md) |
| 0.36 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.37 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.37 | 1 | [BadgedBox](spark-badgedbox.md) |
| 0.37 | 2 | [PermanentNavigationDrawer](spark-permanentnavigationdrawer.md), [SparkPermanentNavigationDrawer](spark-sparkpermanentnavigationdrawer.md) |
| 0.37 | 1 | [NavigationRail](spark-navigationrail.md) |
| 0.37 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.37 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.38 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.38 | 1 | [SparkNavigationRail](spark-sparknavigationrail.md) |
| 0.38 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.38 | 3 | [TagFilled](spark-tagfilled.md), [TagOutlined](spark-tagoutlined.md), [TagTinted](spark-tagtinted.md) |
| 0.38 | 1 | [Horizontal](spark-horizontal.md) |
| 0.38 | 1 | [Ai](spark-ai.md) |
| 0.39 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.39 | 1 | [Vertical](spark-vertical.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt`
- Read on 2026-12-02
- Fingerprint `bd2b96877c83`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
