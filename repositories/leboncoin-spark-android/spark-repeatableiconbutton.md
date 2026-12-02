---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/RepeatableIconButton.kt:RepeatableIconButton
name: RepeatableIconButton
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 71.1
dimensions:
  accessibility: 1
  api-design: 0.9286
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.3334
  resilience: 0
  security: 1
  testing: 0.8923
  token-compliance: 0.5
  versioning: null
findings: 12
failing:
  - border-tokens
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - loading-state-handling
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt:InputStepperButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:FilledIconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:FilledTonalIconButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/icons/IconButton.kt:OutlinedIconButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/toggles/CheckboxConfigurator.kt:ConfigedCheckbox
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b4548449139c
---

# RepeatableIconButton

[← all components](../../README.md) · 71.1 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title RepeatableIconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RepeatableIconButton"]{1.000, 0.500, 0.929, 0.071, 0.892, 0.333, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 2 | 50%, below threshold |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: sparkIcon, contentDescription, enabled, colors, shape, onClick, modifier, interactionSource. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RepeatOnLongPress  clickable  ·  disabled="(dynamic)"
IconButton         clickable  ·  disabled="(dynamic)"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **RepeatOnLongPress** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [RepeatOnLongPress](spark-repeatonlongpress.md) | — | 71.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkNudger](spark-sparknudger.md) | 82.3 |

## How it compares

```mermaid
quadrantChart
    title RepeatableIconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RepeatableIconButton: [0.93, 0.50] radius: 8, color: #1a7f37
    InputStepperButton: [0.82, 0.43]
    FilledIconButton +1 tied: [0.45, 0.79]
    OutlinedIconButton: [0.43, 0.81]
    ConfigedCheckbox: [0.32, 0.49]
    Checkbox +1 tied: [0.17, 0.90]
    IconButton · spark: [0.11, 0.79]
    SparkButtonBoost: [0.09, 0.82]
    IconButtonFilled +2 tied: [0.08, 0.89]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [InputStepperButton](spark-inputstepperbutton.md) |
| 0.31 | 2 | [FilledIconButton](spark-fillediconbutton.md), [FilledTonalIconButton](spark-filledtonaliconbutton.md) |
| 0.31 | 1 | [OutlinedIconButton](spark-outlinediconbutton.md) |
| 0.32 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.33 | 2 | [Checkbox](spark-checkbox.md), [Standalone](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.33 | 1 | [IconButton · spark](spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.33 | 1 | [SparkButtonBoost](spark-sparkbuttonboost.md) |
| 0.33 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.33 | 1 | [ButtonTinted](spark-buttontinted.md) |
| 0.33 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.34 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.34 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.35 | 1 | [ButtonFilled](spark-buttonfilled.md) |
| 0.35 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.35 | 1 | [NavigationDrawerItem](spark-navigationdraweritem.md) |
| 0.35 | 2 | [SparkButtonPrimary](spark-sparkbuttonprimary.md), [SparkButtonSecondary](spark-sparkbuttonsecondary.md) |
| 0.35 | 1 | [UpNavigationIcon](spark-upnavigationicon.md) |
| 0.36 | 2 | [FloatingActionButton](spark-floatingactionbutton.md), [SmallFloatingActionButton](spark-smallfloatingactionbutton.md) |
| 0.36 | 2 | [ButtonContrast](spark-buttoncontrast.md), [ButtonGhost](spark-buttonghost.md) |
| 0.36 | 1 | [SparkButtonAi](spark-sparkbuttonai.md) |
| 0.36 | 1 | [LargeFloatingActionButton](spark-largefloatingactionbutton.md) |
| 0.36 | 1 | [SparkCheckbox](spark-sparkcheckbox.md) |
| 0.36 | 1 | [TextFieldIconButton](spark-textfieldiconbutton.md) |
| 0.36 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.37 | 1 | [SparkSelectTrailingIcon](spark-sparkselecttrailingicon.md) |
| 0.37 | 1 | [CheckboxLabelled](spark-checkboxlabelled.md) |
| 0.37 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.37 | 1 | [SparkChip](spark-sparkchip.md) |
| 0.37 | 1 | [SparkButtonSuccess](spark-sparkbuttonsuccess.md) |
| 0.37 | 1 | [SparkButtonTertiary](spark-sparkbuttontertiary.md) |
| 0.37 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.37 | 1 | [ButtonOutlined](spark-buttonoutlined.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/RepeatableIconButton.kt`
- Read on 2026-12-02
- Fingerprint `b4548449139c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
