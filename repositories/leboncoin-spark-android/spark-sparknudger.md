---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkNudger.kt:SparkNudger
name: SparkNudger
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 82.34
dimensions:
  accessibility: 1
  api-design: 0.9
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - few-runtime-dependencies
  - input-documentation
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:InputForm
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:NudgerForm
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/stepper/StepperExamples.kt:CustomStepper
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:Nudger
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingInput.kt:RatingInput
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cb45118bee87
---

# SparkNudger

[← all components](../../README.md) · 82.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkNudger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkNudger"]{1.000, 1.000, 0.900, 0.375, 0.892, 0.333, 1.000, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 90% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onValueChange, modifier, range, suffix, placeholder, step, enabled, flexible, interactionSource, testTag, allowSemantics. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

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

4 elements, nested 2 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Row                      disabled="(dynamic)"  ·  2 styles, 1 hardcoded
├─ RepeatableIconButton  name ""  ·  clickable  ·  disabled="(dynamic)"  ·  2 styles
├─ MiddleText            disabled="(dynamic)"  ·  1 styles
└─ RepeatableIconButton  name ""  ·  clickable  ·  disabled="(dynamic)"  ·  2 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [MiddleText](spark-middletext.md) | — | 75.2 |
| [RepeatableIconButton](spark-repeatableiconbutton.md) | — | 71.1 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [NudgerForm](spark-nudgerform.md) | 83.9 |
| [Nudger](spark-nudger.md) | 84.6 |

## How it compares

```mermaid
quadrantChart
    title SparkNudger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkNudger: [0.93, 0.50] radius: 8, color: #1a7f37
    InputForm +1 tied: [0.82, 0.56]
    CustomStepper: [0.78, 0.13]
    Nudger: [0.59, 0.58]
    RatingInput: [0.57, 0.38]
    SparkIconToggleButton: [0.16, 0.25]
    SparkTextEditor: [0.16, 0.13]
    ButtonToggle: [0.10, 0.10]
    MultilineTextField: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.40 | 1 | [CustomStepper](spark-catalog-customstepper.md) |
| 0.40 | 1 | [Nudger](spark-nudger.md) |
| 0.40 | 1 | [RatingInput](spark-ratinginput.md) |
| 0.42 | 1 | [SparkIconToggleButton](spark-sparkicontogglebutton.md) |
| 0.42 | 1 | [SparkTextEditor](../leboncoin-spark-ios/sparkcomponenttextinput-sparktexteditor.md) |
| 0.42 | 1 | [ButtonToggle](spark-catalog-buttontoggle.md) |
| 0.42 | 1 | [MultilineTextField](spark-multilinetextfield.md) |
| 0.43 | 1 | [Input](spark-input.md) |
| 0.44 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.44 | 1 | [SparkTextField](spark-sparktextfield.md) |
| 0.44 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.44 | 1 | [SparkTab](spark-sparktab.md) |
| 0.45 | 1 | [Stepper](spark-stepper.md) |
| 0.45 | 1 | [StepperForm](spark-stepperform.md) |
| 0.45 | 1 | [IconButton · spark](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.45 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.45 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.45 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.46 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.46 | 1 | [TextField](spark-textfield.md) |
| 0.47 | 1 | [Tab](spark-tab.md) |
| 0.47 | 1 | [SparkChipSelectable](spark-sparkchipselectable.md) |
| 0.47 | 1 | [IconButton · spark](spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.47 | 2 | [Standalone](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-standalone.md), [Switch](spark-switch.md) |
| 0.47 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.48 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.48 | 1 | [ColorClear](../ant-design-ant-design/antd-colorclear.md) |
| 0.48 | 1 | [SparkSwitch](spark-sparkswitch.md) |
| 0.48 | 1 | [ConfiguredRating](spark-catalog-configuredrating.md) |
| 0.48 | 1 | [PreviewFileClearButton](spark-previewfileclearbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkNudger.kt`
- Read on 2026-12-02
- Fingerprint `cb45118bee87`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
