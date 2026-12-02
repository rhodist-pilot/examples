---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift:TextField
name: TextField
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 77.81
dimensions:
  accessibility: 0.6923
  api-design: 0.7857
  code-quality: 1
  composition: 0.5
  dependencies: 1
  documentation: 0.2857
  i18n: 0.4286
  performance: 1
  resilience: 1
  security: 1
  testing: 0.7077
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - form-field-name
  - input-documentation
  - input-naming
  - interaction-tests
  - style-overrides
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift:TextFieldConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/ToggleConfigurationItemView.swift:ToggleConfigurationItemView
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/UIKit/TextFieldUIView.swift:TextFieldUIView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorTokensConfigurationItemView.swift:ColorTokensConfigurationItemView
  - umijs/dumi#theme-default/slots/SearchBar/Input.js:Input
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 8978c180cb16
---

# TextField

[← all components](../../README.md) · 77.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TextField"]{0.692, 1.000, 0.786, 0.286, 0.708, 1.000, 1.000, 1.000, 0.429, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 5 of 5 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 71% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 43%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: keyboardType, name, placeholder, text. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: text (ref). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TextField  text from computed  ·  5 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextField** — Interactive, with no accessible name.
- (!) **TextField** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldConfigurationItemView: [0.82, 0.53]
    ToggleConfigurationItemView: [0.45, 0.52]
    TextFieldUIView: [0.35, 0.38]
    ColorTokensConfigurationItemView: [0.14, 0.34]
    Input · dumi: [0.11, 0.30]
    Input · playground-react: [0.10, 0.10]
    TextEditorUIView: [0.10, 0.56]
    SparkToggle: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [TextFieldConfigurationItemView](sparkdemo-textfieldconfigurationitemview.md) |
| 0.32 | 1 | [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) |
| 0.34 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.38 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.38 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.38 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.39 | 1 | [TextEditorUIView](spark-texteditoruiview.md) |
| 0.39 | 1 | [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) |
| 0.39 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.39 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.39 | 1 | [FileUploadPreviewFileViewer](sparkcomponentfileupload-fileuploadpreviewfileviewer.md) |
| 0.40 | 1 | [SparkRadioButton](sparkcomponentselectioncontrols-sparkradiobutton.md) |
| 0.40 | 1 | [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) |
| 0.40 | 1 | [SparkTextEditor](sparkcomponenttextinput-sparktexteditor.md) |
| 0.41 | 1 | [CommandInput](../huntabyte-bits-ui/bits-ui-commandinput.md) |
| 0.41 | 1 | [IconButton](../leboncoin-spark-web/spark-ui-components-iconbutton.md) |
| 0.41 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.41 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.42 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.42 | 2 | [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-linkbutton.md), [LinkButton · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-linkbutton.md) |
| 0.42 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.42 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.42 | 1 | [SparkRatingInput](sparkcomponentrating-sparkratinginput.md) |
| 0.42 | 1 | [StepperConfigurationItemView](sparkdemo-stepperconfigurationitemview.md) |
| 0.43 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.43 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.43 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.43 | 1 | [Textarea](../leboncoin-spark-web/spark-ui-components-textarea.md) |
| 0.43 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.43 | 1 | [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) |
| 0.43 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.43 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.43 | 1 | [ComboboxInput](../huntabyte-bits-ui/bits-ui-comboboxinput.md) |
| 0.43 | 1 | [Chip.ClearButton](../leboncoin-spark-web/spark-ui-components-chip-clearbutton.md) |
| 0.44 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.44 | 1 | [ChipInput](../leboncoin-spark-android/spark-catalog-chipinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift`
- Read on 2026-12-02
- Fingerprint `8978c180cb16`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
