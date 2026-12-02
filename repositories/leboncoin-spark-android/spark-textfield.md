---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/TextField.kt:TextField
name: TextField
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 84.72
dimensions:
  accessibility: 1
  api-design: 0.7006
  code-quality: 0.9572
  composition: 1
  dependencies: 1
  documentation: 0.625
  i18n: null
  performance: 0.3334
  resilience: 0.5
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - controlled-uncontrolled-support
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-naming
  - loading-state-handling
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/MultilineTextField.kt:MultilineTextField
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:SparkTextField
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/slider/RangeSlider.kt:SparkRangeSlider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:InputForm
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:NudgerForm
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e159aaa82b88
---

# TextField

[← all components](../../README.md) · 84.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TextField"]{1.000, 1.000, 0.701, 0.625, 0.892, 0.333, 0.957, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 1 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 70% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 96% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 20% | The component takes few enough inputs to be understood at a glance. | The component takes 18 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leadingContent (slot), trailingContent (slot). |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input defaults | API Design | 57% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkTextField  disabled="(dynamic)"  ·  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **SparkTextField** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkTextField | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
    MultilineTextField: [0.82, 0.45]
    SparkTextField: [0.35, 0.10]
    SparkRangeSlider: [0.34, 0.41]
    InputForm +1 tied: [0.21, 0.46]
    Nudger: [0.18, 0.49]
    SparkSlider: [0.10, 0.28]
    IconToggleButton: [0.09, 0.56]
    Card: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [MultilineTextField](spark-multilinetextfield.md) |
| 0.31 | 1 | [SparkTextField](spark-sparktextfield.md) |
| 0.31 | 1 | [SparkRangeSlider](spark-sparkrangeslider.md) |
| 0.33 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.34 | 1 | [Nudger](spark-nudger.md) |
| 0.35 | 1 | [SparkSlider](spark-sparkslider.md) |
| 0.35 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.35 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.37 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.37 | 1 | [StepperForm](spark-stepperform.md) |
| 0.37 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.37 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.37 | 1 | [Input](spark-input.md) |
| 0.37 | 1 | [Stepper](spark-stepper.md) |
| 0.38 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.38 | 1 | [ModalNavigationDrawer](spark-modalnavigationdrawer.md) |
| 0.39 | 1 | [FileUploadButton](spark-fileuploadbutton.md) |
| 0.39 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.39 | 1 | [DismissibleNavigationDrawer](spark-dismissiblenavigationdrawer.md) |
| 0.39 | 2 | [MultiChoiceComboBox](spark-multichoicecombobox.md), [SingleChoiceComboBox](spark-singlechoicecombobox.md) |
| 0.39 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.40 | 2 | [CenterAlignedTopAppBar](spark-centeralignedtopappbar.md), [TopAppBar](spark-topappbar.md) |
| 0.40 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |
| 0.40 | 2 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.40 | 1 | [TabGroup](spark-tabgroup.md) |
| 0.40 | 1 | [SelectTextField](spark-selecttextfield.md) |
| 0.40 | 1 | [SingleChoiceDropdown](spark-singlechoicedropdown.md) |
| 0.41 | 1 | [Tab](spark-tab.md) |
| 0.41 | 1 | [Slider](spark-slider.md) |
| 0.41 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.41 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/TextField.kt`
- Read on 2026-12-02
- Fingerprint `e159aaa82b88`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
