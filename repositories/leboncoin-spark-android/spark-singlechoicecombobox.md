---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/ComboBox.kt:SingleChoiceComboBox
name: SingleChoiceComboBox
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 87.26
dimensions:
  accessibility: null
  api-design: 0.6896
  code-quality: 0.9586
  composition: 1
  dependencies: 1
  documentation: 0.8125
  i18n: null
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - controlled-uncontrolled-support
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-naming
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/ComboBox.kt:MultiChoiceComboBox
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/slider/Slider.kt:SparkSlider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/slider/RangeSlider.kt:SparkRangeSlider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:StepperForm
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:Stepper
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d626f15b50c1
---

# SingleChoiceComboBox

[← all components](../../README.md) · 87.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SingleChoiceComboBox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SingleChoiceComboBox"]{1.000, 0.690, 0.813, 0.892, 0.333, 0.959, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 13 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 69%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 81% |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 96% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Input defaults | API Design | 42% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leadingContent (slot), trailingContent (slot). |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Keyboard operability (Accessibility), Focus management (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComboBoxFilterScenario](spark-catalog-comboboxfilterscenario.md) | 54.7 |
| [SingleChoiceComboBoxFilteringSample](spark-singlechoicecomboboxfilteringsample.md) | 67.6 |
| [SingleChoiceComboBoxSample](spark-singlechoicecomboboxsample.md) | 67.6 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [MultiChoiceComboBox](spark-multichoicecombobox.md) | identical |

Where Rhodist could not read what a component renders, the match is based on the rest — its inputs, styles and package — so it means less.

## How it compares

```mermaid
quadrantChart
    title SingleChoiceComboBox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SingleChoiceComboBox +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSlider: [0.82, 0.32]
    SparkRangeSlider: [0.57, 0.39]
    StepperForm: [0.52, 0.27]
    Stepper: [0.32, 0.28]
    FileUploadSingleButton: [0.21, 0.38]
    ButtonSingleSelect: [0.21, 0.43]
    SingleChoiceDropdown: [0.16, 0.10]
    TextField: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [MultiChoiceComboBox](spark-multichoicecombobox.md) |
| 0.37 | 1 | [SparkSlider](spark-sparkslider.md) |
| 0.38 | 1 | [SparkRangeSlider](spark-sparkrangeslider.md) |
| 0.38 | 1 | [StepperForm](spark-stepperform.md) |
| 0.39 | 1 | [Stepper](spark-stepper.md) |
| 0.39 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.39 | 1 | [ButtonSingleSelect](spark-buttonsingleselect.md) |
| 0.39 | 1 | [SingleChoiceDropdown](spark-singlechoicedropdown.md) |
| 0.39 | 1 | [TextField](spark-textfield.md) |
| 0.40 | 1 | [FileUploadButton](spark-fileuploadbutton.md) |
| 0.40 | 1 | [Button](spark-com-adevinta-spark-components-fileupload-fileupload-49784061-button.md) |
| 0.40 | 1 | [SparkDecorationBox](spark-sparkdecorationbox.md) |
| 0.42 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.42 | 1 | [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) |
| 0.42 | 1 | [SelectTextField](spark-selecttextfield.md) |
| 0.42 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.42 | 1 | [Nudger](spark-nudger.md) |
| 0.43 | 1 | [Snackbar](spark-snackbar.md) |
| 0.43 | 1 | [Slider](spark-slider.md) |
| 0.43 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.43 | 1 | [Card](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.43 | 1 | [SparkTextField](spark-sparktextfield.md) |
| 0.44 | 1 | [MultilineTextField](spark-multilinetextfield.md) |
| 0.44 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.44 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.44 | 1 | [Image](spark-image.md) |
| 0.45 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.45 | 1 | [Collapse](../ant-design-ant-design/antd-collapse.md) |
| 0.45 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.45 | 1 | [AlertDialog](spark-alertdialog.md) |
| 0.45 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.45 | 1 | [SparkImage](spark-sparkimage.md) |
| 0.45 | 1 | [SparkSelectionCard](spark-sparkselectioncard.md) |
| 0.45 | 1 | [TooltipBox](spark-tooltipbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/ComboBox.kt`
- Read on 2026-12-02
- Fingerprint `d626f15b50c1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
