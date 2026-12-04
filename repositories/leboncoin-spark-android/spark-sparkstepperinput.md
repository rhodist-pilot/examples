---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt:SparkStepperInput
name: SparkStepperInput
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 69.63
dimensions:
  accessibility: 0.6316
  api-design: 0.8597
  code-quality: 0.9156
  composition: 0.6
  dependencies: 1
  documentation: 0.375
  i18n: 0.5584
  performance: 0
  resilience: 0.5
  security: 1
  testing: 0.8923
  token-compliance: 0.7465
  versioning: null
findings: 18
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - form-field-name
  - form-integration
  - input-documentation
  - labels-from-page
  - loading-state-handling
  - locale-aware-formatting
  - spacing-tokens
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt:InputStepperButton
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButton.kt:SparkIconButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/ui/ColorSelector.kt:ColorSelector
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkNudger.kt:SparkNudger
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/icons/IconPickerItem.kt:IconPickerItem
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 6cd8da0de69b
---

# SparkStepperInput

[← all components](../../README.md) · 69.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkStepperInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkStepperInput"]{0.632, 0.747, 0.860, 0.375, 0.892, 0.000, 0.916, 1.000, 0.558, 0.500, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 6 | 63%, below threshold |
| Design Token Compliance | 0.12 | 60% | 5 of 7 | 75% |
| API Design | 0.10 | 70% | 5 of 7 | 86% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 89% |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 4 | 56% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: textFieldState, value, onIncrement, onDecrement, onCommit, modifier, range, placeholder, suffix, step, enabled, status, flexible, testTag. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Theme compatibility | Design Token Compliance | 55% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

10 elements, nested 6 deep: 3 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
LaunchedEffect
Row                    3 styles, 1 hardcoded
├─ InputStepperButton  name ""  ·  clickable  ·  disabled="(dynamic)"  ·  6 styles, 2 hardcoded
├─ Box                 6 styles, 2 hardcoded
│  └─ BasicTextField   disabled="(dynamic)"  ·  4 styles, 4 hardcoded
│     └─ Row           1 styles, 1 hardcoded
│        ├─ Box        1 styles
│        │  └─ Text    text from prop  ·  when textFieldState.text is empty  ·  2 styles
│        └─ Text       text from prop  ·  when suffix has items and textFieldState.text has items  ·  2 styles, 1 hardcoded
└─ InputStepperButton  name ""  ·  clickable  ·  disabled="(dynamic)"  ·  6 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Row** — 1 hardcoded style value that could come from design tokens.
- (~) **InputStepperButton** — 2 hardcoded style values that could come from design tokens.
- (~) **Box** — 2 hardcoded style values that could come from design tokens.
- (!) **BasicTextField** — Interactive, with no accessible name.
- (!) **BasicTextField** — Responds to pointer input but not to the keyboard.
- (~) **BasicTextField** — 4 hardcoded style values that could come from design tokens.
- (~) **Row** — 1 hardcoded style value that could come from design tokens.
- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (~) **InputStepperButton** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [InputStepperButton](spark-inputstepperbutton.md) | — | 75.3 |
| LaunchedEffect | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Input](spark-input.md) | 85.6 |

## How it compares

```mermaid
quadrantChart
    title SparkStepperInput
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkStepperInput: [0.93, 0.50] radius: 8, color: #1a7f37
    InputStepperButton: [0.82, 0.64]
    SparkIconButton: [0.37, 0.63]
    ColorSelector: [0.32, 0.27]
    SparkNudger: [0.30, 0.76]
    IconPickerItem: [0.16, 0.33]
    RepeatableIconButton: [0.10, 0.65]
    TextLinkButton: [0.09, 0.90]
    ConfiguredSwitch: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.47 | 1 | [InputStepperButton](spark-inputstepperbutton.md) |
| 0.51 | 1 | [SparkIconButton](spark-sparkiconbutton.md) |
| 0.52 | 1 | [ColorSelector](spark-catalog-colorselector.md) |
| 0.52 | 1 | [SparkNudger](spark-sparknudger.md) |
| 0.53 | 1 | [IconPickerItem](spark-catalog-iconpickeritem.md) |
| 0.54 | 1 | [RepeatableIconButton](spark-repeatableiconbutton.md) |
| 0.54 | 1 | [TextLinkButton](spark-textlinkbutton.md) |
| 0.54 | 1 | [ConfiguredSwitch](spark-catalog-configuredswitch.md) |
| 0.54 | 1 | [PreviewFile](spark-previewfile.md) |
| 0.55 | 1 | [SparkIconToggleButton](spark-sparkicontogglebutton.md) |
| 0.55 | 1 | [MiddleText](spark-middletext.md) |
| 0.55 | 1 | [CustomStepper](spark-catalog-customstepper.md) |
| 0.55 | 1 | [SparkTab](spark-sparktab.md) |
| 0.55 | 1 | [ConfigedCheckbox](spark-catalog-configedcheckbox.md) |
| 0.56 | 1 | [ConfiguredRadioButton](spark-catalog-configuredradiobutton.md) |
| 0.56 | 1 | [Button](spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.56 | 1 | [TextLink](spark-textlink.md) |
| 0.56 | 1 | [Handle](spark-handle.md) |
| 0.56 | 1 | [SparkTextField](spark-sparktextfield.md) |
| 0.56 | 1 | [CounterControls](spark-catalog-countercontrols.md) |
| 0.56 | 1 | [SparkNavigationRailItem](spark-sparknavigationrailitem.md) |
| 0.56 | 1 | [SparkSnackbar](spark-sparksnackbar.md) |
| 0.56 | 1 | [Input](spark-input.md) |
| 0.57 | 1 | [RatingInput](spark-ratinginput.md) |
| 0.57 | 1 | [Field](../acme-design-system/fixture-feature-lit-base-class-field.md) |
| 0.57 | 1 | [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.57 | 1 | [ButtonToggle](spark-catalog-buttontoggle.md) |
| 0.57 | 1 | [SparkNavigationDrawerItem](spark-sparknavigationdraweritem.md) |
| 0.57 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.58 | 2 | [InputForm](spark-inputform.md), [NudgerForm](spark-nudgerform.md) |
| 0.58 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.58 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.58 | 1 | [SparkText](spark-core-sparktext.md) |
| 0.58 | 1 | [Combobox.Input](../leboncoin-spark-web/spark-ui-components-combobox-input.md) |
| 0.58 | 1 | [TextField](../acme-design-system/acme-react-textfield.md) |
| 0.58 | 1 | [NzCronExpressionInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt`
- Read on 2026-12-04
- Fingerprint `6cd8da0de69b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
