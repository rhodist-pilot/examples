---
component: acme/ui-components#scoring-date-picker/src/DatePicker/DatePicker.tsx:DatePicker
name: DatePicker
repository: acme/ui-components
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 94.23
dimensions:
  accessibility: 0.8323
  api-design: 0.9381
  code-quality: 0.907
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 0.7667
  performance: 1
  resilience: 0.9556
  security: 1
  testing: 1
  token-compliance: 0.9532
  versioning: null
findings: 5
failing:
  - form-field-name
  - input-defaults
  - semantic-elements
  - simple-functions
  - translatable-text
similar:
  - acme/design-system#src/TextField/TextField.tsx:TextField
  - acme/design-system#src/Dialog/Dialog.tsx:Dialog
  - acme/ui-components#scoring-button-good/src/Button/Button.tsx:Button
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/stepper/internal/SparkStepperInput.kt:SparkStepperInput
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: aafaeec8c582
---

# DatePicker

[← all components](../../README.md) · 94.2 · react · acme/ui-components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DatePicker
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["DatePicker"]{0.832, 0.953, 0.938, 1.000, 1.000, 1.000, 0.907, 1.000, 0.767, 0.956, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 8 of 10 | 83% |
| Design Token Compliance | 0.12 | 60% | 8 of 8 | 95% |
| API Design | 0.10 | 70% | 5 of 6 | 94% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 5 of 5 | 100% |
| Performance | 0.05 | 60% | 5 of 5 · 1 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 7 of 8 | 91% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 4 of 5 | 77% |
| Resilience & Error Handling | 0.05 | 50% | 4 of 4 | 96% |
| Composition & Integration | 0.05 | 50% | 4 of 4 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Translatable text | Internationalization | 47% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Semantic elements | Accessibility | 60% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 65% | No function in the component is too complex to follow. | The most complex function scores 17 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `scoring-date-picker/src/DatePicker/DatePicker.tsx:131` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

21 elements, nested 6 deep: 6 interactive, 5 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div                  text from computed  ·  5 styles, 3 hardcoded
├─ label             text from prop  ·  5 styles, 1 hardcoded
├─ input             aria-describedby="(dynamic)"  ·  9 styles, 1 hardcoded
├─ button            aria-label="(dynamic)"  ·  aria-expanded="(dynamic)"  ·  aria-controls="(dynamic)"  ·  7 styles, 2 hardcoded
│  └─ span           name "📅"  ·  aria-hidden="true"
└─ div               text from computed  ·  when open is true  ·  onKeyDown  ·  role="dialog"  ·  aria-modal="true"  ·  aria-labelledby="(dynamic)"  ·  10 styles, 3 hardcoded
   ├─ div            3 styles, 2 hardcoded
   │  ├─ div         2 styles, 1 hardcoded
   │  │  ├─ button   name "Previous month"  ·  aria-label="Previous month"  ·  8 styles, 1 hardcoded
   │  │  │  └─ span  name "‹"  ·  aria-hidden="true"
   │  │  └─ button   name "Next month"  ·  aria-label="Next month"  ·  8 styles, 1 hardcoded
   │  │     └─ span  name "›"  ·  aria-hidden="true"
   │  ├─ h2          text from i18n  ·  6 styles, 2 hardcoded
   │  └─ p           text from i18n  ·  4 styles, 2 hardcoded
   ├─ p              name "Loading available dates…"  ·  when loading is true  ·  role="status"  ·  3 styles, 1 hardcoded
   ├─ p              text from prop  ·  when error is provided  ·  role="alert"  ·  3 styles, 1 hardcoded
   ├─ p              name "No dates are available in this month."  ·  when loading is false and error is not provided and selectable is empty  ·  3 styles, 1 hardcoded
   ├─ div            text from i18n  ·  role="grid"  ·  aria-labelledby="(dynamic)"  ·  2 styles, 1 hardcoded
   │  └─ button      text from i18n  ·  for each item  ·  onKeyDown  ·  role="gridcell"  ·  aria-selected="(dynamic)"  ·  aria-label="(dynamic)"  ·  16 styles, 3 hardcoded
   ├─ children       text from prop  ·  slot: default
   └─ button         name "Close"  ·  8 styles, 2 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 3 hardcoded style values that could come from design tokens.
- (~) **label** — 1 hardcoded style value that could come from design tokens.
- (!) **input** — Interactive, with no accessible name.
- (~) **input** — 1 hardcoded style value that could come from design tokens.
- (~) **button** — 2 hardcoded style values that could come from design tokens.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **div** — 3 hardcoded style values that could come from design tokens.
- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (~) **button** — 1 hardcoded style value that could come from design tokens.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **button** — 1 hardcoded style value that could come from design tokens.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **h2** — 2 hardcoded style values that could come from design tokens.
- (~) **p** — 2 hardcoded style values that could come from design tokens.
- (~) **p** — 1 hardcoded style value that could come from design tokens.
- (i) **p** — Text written directly into the component, not through translation.
- (~) **p** — 1 hardcoded style value that could come from design tokens.
- (~) **p** — 1 hardcoded style value that could come from design tokens.
- (i) **p** — Text written directly into the component, not through translation.
- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (~) **button** — 3 hardcoded style values that could come from design tokens.
- (~) **button** — 2 hardcoded style values that could come from design tokens.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title DatePicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DatePicker: [0.93, 0.50] radius: 8, color: #1a7f37
    TextField: [0.82, 0.41]
    Dialog · acme/react: [0.63, 0.36]
    Button · fixture/scoring-button-good: [0.57, 0.54]
    SparkStepperInput: [0.48, 0.28]
    Button · fixture/calibration-react: [0.33, 0.51]
    Button · acme/react: [0.24, 0.49]
    Field: [0.13, 0.45]
    Switch: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.67 | 1 | [TextField](../acme-design-system/acme-react-textfield.md) |
| 0.68 | 1 | [Dialog · @acme/react](../acme-design-system/acme-react-dialog.md) |
| 0.68 | 1 | [Button · @fixture/scoring-button-good](fixture-scoring-button-good-button.md) |
| 0.69 | 1 | [SparkStepperInput](../leboncoin-spark-android/spark-sparkstepperinput.md) |
| 0.70 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.71 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.71 | 1 | [Field](../acme-design-system/fixture-feature-lit-base-class-field.md) |
| 0.72 | 1 | [Switch](../acme-design-system/acme-react-switch.md) |
| 0.72 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.72 | 1 | [SparkIconButton](../leboncoin-spark-android/spark-sparkiconbutton.md) |
| 0.72 | 1 | [ColorSelector](../leboncoin-spark-android/spark-catalog-colorselector.md) |
| 0.72 | 1 | [Tab](../acme-design-system/acme-react-tab.md) |
| 0.72 | 1 | [Rating](../leboncoin-spark-web/spark-ui-components-rating.md) |
| 0.72 | 1 | [SparkIconToggleButton](../leboncoin-spark-android/spark-sparkicontogglebutton.md) |
| 0.72 | 1 | [NzModalFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalfooter.md) |
| 0.72 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.72 | 1 | [Toast](../acme-design-system/fixture-feature-vue-imported-props-toast.md) |
| 0.73 | 1 | [Toggle](../acme-design-system/fixture-feature-angular-host-toggle.md) |
| 0.73 | 1 | [Dialog · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-dialog.md) |
| 0.73 | 1 | [Button · @fixture/calibration-angular](../acme-design-system/fixture-calibration-angular-button.md) |
| 0.73 | 1 | [NzTransfer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztransfer.md) |
| 0.73 | 1 | [Button · @fixture/calibration-svelte](../acme-design-system/fixture-calibration-svelte-button.md) |
| 0.73 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.73 | 1 | [Button · acme-button](../acme-design-system/acme-button-button.md) |
| 0.73 | 1 | [Combobox.Input](../leboncoin-spark-web/spark-ui-components-combobox-input.md) |
| 0.73 | 1 | [EdgeToEdgeExample](../leboncoin-spark-android/spark-catalog-edgetoedgeexample.md) |
| 0.73 | 1 | [PreviewFile](../leboncoin-spark-android/spark-previewfile.md) |
| 0.73 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.73 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.74 | 1 | [Checkbox](../acme-design-system/acme-react-checkbox.md) |
| 0.74 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.74 | 1 | [Alert](../acme-design-system/fixture-feature-vue-jsx-alert.md) |
| 0.74 | 1 | [IconPickerItem](../leboncoin-spark-android/spark-catalog-iconpickeritem.md) |
| 0.74 | 1 | [NzInputNumber](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) |
| 0.74 | 1 | [SenderSwitch](../ant-design-x/ant-design-x-senderswitch.md) |
| 0.74 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.74 | 1 | [InputStepperButton](../leboncoin-spark-android/spark-inputstepperbutton.md) |
| 0.74 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.74 | 1 | [Tag.CheckableTag](../ant-design-ant-design/antd-tag-checkabletag.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scoring-date-picker/src/DatePicker/DatePicker.tsx`
- Read on 2026-12-02
- Fingerprint `aafaeec8c582`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
