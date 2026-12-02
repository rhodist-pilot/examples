---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonContrast.kt:IconToggleButtonContrast
name: IconToggleButtonContrast
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 90.77
dimensions:
  accessibility: 1
  api-design: 0.9167
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.8125
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonFilled.kt:IconToggleButtonFilled
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonGhost.kt:IconToggleButtonGhost
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonOutlined.kt:IconToggleButtonOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonTinted.kt:IconToggleButtonTinted
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/Switch.kt:Standalone
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 5457b40f0026
---

# IconToggleButtonContrast

[← all components](../../README.md) · 90.8 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title IconToggleButtonContrast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["IconToggleButtonContrast"]{1.000, 1.000, 0.917, 0.813, 0.892, 0.333, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 92% |
| Documentation | 0.10 | 70% | 5 of 7 | 81% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkIconToggleButton  toggleableState="(dynamic)"  ·  disabled="(dynamic)"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkIconToggleButton](spark-sparkicontogglebutton.md) | — | 75.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ConfiguredIconToggleButton](spark-catalog-configuredicontogglebutton.md) | 63.3 |

## Measures the same as

Rhodist measured this component as identical to 4 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [IconToggleButtonFilled](spark-icontogglebuttonfilled.md) | identical |
| [IconToggleButtonGhost](spark-icontogglebuttonghost.md) | identical |
| [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md) | identical |
| [IconToggleButtonTinted](spark-icontogglebuttontinted.md) | identical |

## How it compares

```mermaid
quadrantChart
    title IconToggleButtonContrast
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconToggleButtonContrast +4 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Standalone +1 tied: [0.82, 0.50]
    IconToggleButton: [0.47, 0.25]
    OutlinedIconToggleButton: [0.35, 0.29]
    FilledIconToggleButton +1 tied: [0.34, 0.25]
    Card: [0.20, 0.53]
    SparkSwitch: [0.17, 0.10]
    SwitchLabelled: [0.11, 0.44]
    Nudger: [0.08, 0.18]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 4 | [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.08 | 2 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.18 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.21 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.22 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.26 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.26 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.28 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.29 | 1 | [Nudger](spark-nudger.md) |
| 0.29 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.31 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.32 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.32 | 1 | [Input](spark-input.md) |
| 0.33 | 1 | [Stepper](spark-stepper.md) |
| 0.34 | 1 | [StepperForm](spark-stepperform.md) |
| 0.34 | 1 | [Circular](spark-circular.md) |
| 0.35 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.35 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.35 | 1 | [TextFieldIconToggleButton](spark-textfieldicontogglebutton.md) |
| 0.35 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.36 | 1 | [Progressbar](spark-progressbar.md) |
| 0.36 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.36 | 1 | [Badge](spark-badge.md) |
| 0.36 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.36 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.36 | 1 | [Illustration](spark-illustration.md) |
| 0.37 | 1 | [CustomStepper](spark-catalog-customstepper.md) |
| 0.37 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.37 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.37 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.37 | 1 | [Spacer](spark-core-spacer.md) |
| 0.37 | 1 | [Spinner](spark-spinner.md) |
| 0.37 | 1 | [TextField](spark-textfield.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/toggle/IconToggleButtonContrast.kt`
- Read on 2026-12-02
- Fingerprint `5457b40f0026`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
