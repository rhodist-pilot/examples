---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt:SparkTextField
name: SparkTextField
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 75.36
dimensions:
  accessibility: 0.75
  api-design: 0.7292
  code-quality: 0.6792
  composition: 1
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.8923
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - controlled-uncontrolled-support
  - few-inputs
  - few-runtime-dependencies
  - form-field-name
  - input-documentation
  - input-naming
  - locale-aware-formatting
  - simple-functions
  - small-files
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/TextField.kt:TextField
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:InputForm
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:NudgerForm
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/Stepper.kt:Nudger
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/MultilineTextField.kt:MultilineTextField
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 87308b96d212
---

# SparkTextField

[← all components](../../README.md) · 75.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkTextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkTextField"]{0.750, 1.000, 0.729, 0.375, 0.892, 0.333, 0.679, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 5 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 73% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 · 2 could not be checked | 68%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 4 of 4 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 22 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, onValueChange, enabled, readOnly, required, label, placeholder, helper, counter, leadingContent, trailingContent, state, stateMessage, visualTransformation, keyboardOptions, keyboardActions, singleLine, maxLines, minLines, modifier, shape, interactionSource. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1777 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: leadingContent (slot), trailingContent (slot). |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Complexity | Code Quality | 45% | No function in the component is too complex to follow. | The most complex function scores 21 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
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

6 elements, nested 4 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CompositionLocalProvider
└─ BasicTextField                    disabled="(dynamic)"  ·  1 styles
   └─ SparkDecorationBox             disabled="(dynamic)"
      ├─ OutlinedBorderContainerBox
      ├─ Label
      └─ PlaceHolder
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **BasicTextField** — Interactive, with no accessible name.
- (!) **BasicTextField** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositionLocalProvider | — | _not audited_ |
| Label | — | _not audited_ |
| [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) | — | 86.3 |
| [PlaceHolder](spark-placeholder.md) | — | 76.7 |
| [SparkDecorationBox](spark-sparkdecorationbox.md) | — | 73.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SparkTextField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkTextField: [0.93, 0.50] radius: 8, color: #1a7f37
    TextField: [0.82, 0.88]
    InputForm +1 tied: [0.71, 0.85]
    Nudger: [0.46, 0.88]
    MultilineTextField: [0.45, 0.84]
    SparkRangeSlider: [0.19, 0.80]
    Input: [0.18, 0.90]
    StepperForm: [0.17, 0.61]
    SparkSlider: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [TextField](spark-textfield.md) |
| 0.32 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.35 | 1 | [Nudger](spark-nudger.md) |
| 0.35 | 1 | [MultilineTextField](spark-multilinetextfield.md) |
| 0.38 | 1 | [SparkRangeSlider](spark-sparkrangeslider.md) |
| 0.38 | 1 | [Input](spark-input.md) |
| 0.38 | 1 | [StepperForm](spark-stepperform.md) |
| 0.39 | 1 | [SparkSlider](spark-sparkslider.md) |
| 0.39 | 1 | [Stepper](spark-stepper.md) |
| 0.40 | 1 | [CustomStepper](spark-catalog-customstepper.md) |
| 0.41 | 1 | [IconToggleButton](spark-icontogglebutton.md) |
| 0.42 | 1 | [Card · spark](spark-kotlin-com-adevinta-spark-components-toggles-switch-a7131650-card.md) |
| 0.42 | 1 | [SelectTextField](spark-selecttextfield.md) |
| 0.42 | 1 | [OutlinedIconToggleButton](spark-outlinedicontogglebutton.md) |
| 0.43 | 1 | [SingleChoiceDropdown](spark-singlechoicedropdown.md) |
| 0.43 | 2 | [FilledIconToggleButton](spark-filledicontogglebutton.md), [FilledTonalIconToggleButton](spark-filledtonalicontogglebutton.md) |
| 0.43 | 2 | [MultiChoiceComboBox](spark-multichoicecombobox.md), [SingleChoiceComboBox](spark-singlechoicecombobox.md) |
| 0.43 | 1 | [SparkSelectionCard](spark-sparkselectioncard.md) |
| 0.44 | 1 | [SwitchLabelled](spark-switchlabelled.md) |
| 0.44 | 5 | [IconToggleButtonContrast](spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](spark-icontogglebuttonfilled.md), [IconToggleButtonGhost](spark-icontogglebuttonghost.md), [IconToggleButtonOutlined](spark-icontogglebuttonoutlined.md), [IconToggleButtonTinted](spark-icontogglebuttontinted.md) |
| 0.44 | 1 | [SparkNudger](spark-sparknudger.md) |
| 0.44 | 1 | [RangeSlider](spark-rangeslider.md) |
| 0.45 | 1 | [FileUploadButton](spark-fileuploadbutton.md) |
| 0.45 | 1 | [Button](spark-com-adevinta-spark-components-fileupload-fileupload-49784061-button.md) |
| 0.45 | 1 | [Dropdown](spark-com-adevinta-spark-components-textfields-dropdown-355f2820-dropdown.md) |
| 0.45 | 1 | [SparkTab](spark-sparktab.md) |
| 0.45 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) |
| 0.45 | 1 | [Tab](spark-tab.md) |
| 0.45 | 1 | [Slider](spark-slider.md) |
| 0.46 | 1 | [Card · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) |
| 0.46 | 1 | [InfiniteScroll](../ankeetmaini-react-infinite-scroll-component/react-infinite-scroll-component-infinitescroll.md) |
| 0.46 | 1 | [TooltipBox](spark-tooltipbox.md) |
| 0.46 | 1 | [MultiChoiceDropdown](spark-multichoicedropdown.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/SparkTextField.kt`
- Read on 2026-12-02
- Fingerprint `87308b96d212`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
