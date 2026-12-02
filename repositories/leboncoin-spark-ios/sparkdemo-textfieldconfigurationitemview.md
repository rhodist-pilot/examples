---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift:TextFieldConfigurationItemView
name: TextFieldConfigurationItemView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.26
dimensions:
  accessibility: 0.6923
  api-design: 0.7857
  code-quality: 1
  composition: 0.5
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.7077
  token-compliance: 1
  versioning: 1
findings: 9
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - form-field-name
  - input-documentation
  - input-naming
  - interaction-tests
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/ToggleConfigurationItemView.swift:ToggleConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift:TextField
  - leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/Preview/View/Internal/FileUploadPreviewFileViewer.swift:FileUploadPreviewFileViewer
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/command/components/command-input.svelte:CommandInput
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 055d4ce4da0a
---

# TextFieldConfigurationItemView

[← all components](../../README.md) · 79.3 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextFieldConfigurationItemView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TextFieldConfigurationItemView"]{0.692, 1.000, 0.786, 0.286, 0.708, 1.000, 1.000, 1.000, 1.000, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 71% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 50% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: keyboardType, name, orientation, placeholder, text. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: text (ref). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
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

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ConfigurationItemView  1 styles
└─ TextField
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **TextField** — Interactive, with no accessible name.
- (!) **TextField** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ConfigurationItemView](sparkdemo-configurationitemview.md) | — | 86.6 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TypographyCustomView](sparkdemo-typographycustomview.md) | 72.9 |
| [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) | 86.0 |

## How it compares

```mermaid
quadrantChart
    title TextFieldConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    ToggleConfigurationItemView: [0.82, 0.49]
    TextField: [0.79, 0.45]
    FileUploadPreviewFileViewer: [0.29, 0.11]
    ColorSchemeConfigurationItemView: [0.25, 0.67]
    CommandInput: [0.14, 0.10]
    TextFieldCommonConfigurationView: [0.12, 0.72]
    ColorTokensConfigurationItemView: [0.10, 0.23]
    ProgressBarView: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) |
| 0.26 | 1 | [TextField](sparkdemo-textfield.md) |
| 0.33 | 1 | [FileUploadPreviewFileViewer](sparkcomponentfileupload-fileuploadpreviewfileviewer.md) |
| 0.34 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.35 | 1 | [CommandInput](../huntabyte-bits-ui/bits-ui-commandinput.md) |
| 0.36 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.36 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.36 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.36 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.36 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.37 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.37 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.37 | 1 | [StepperConfigurationItemView](sparkdemo-stepperconfigurationitemview.md) |
| 0.38 | 1 | [SparkToggle](sparkcomponentselectioncontrols-sparktoggle.md) |
| 0.38 | 1 | [SliderConfigurationItemView](sparkdemo-sliderconfigurationitemview.md) |
| 0.38 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.38 | 1 | [ComboboxInput](../huntabyte-bits-ui/bits-ui-comboboxinput.md) |
| 0.38 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.38 | 1 | [SparkRadioButton](sparkcomponentselectioncontrols-sparkradiobutton.md) |
| 0.38 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.38 | 1 | [SparkCheckbox](sparkcomponentselectioncontrols-sparkcheckbox.md) |
| 0.39 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.39 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.39 | 1 | [Popover.CloseButton](../leboncoin-spark-web/spark-ui-components-popover-closebutton.md) |
| 0.39 | 1 | [Dropdown.Divider](../leboncoin-spark-web/spark-ui-components-dropdown-divider.md) |
| 0.39 | 1 | [CheckboxDemoCustom](../huntabyte-bits-ui/docs-checkboxdemocustom.md) |
| 0.39 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.39 | 1 | [PresenceLayer](../huntabyte-bits-ui/bits-ui-presencelayer.md) |
| 0.40 | 9 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](../leboncoin-spark-web/spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md), [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) and 3 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/TextFieldConfigurationItemView.swift`
- Read on 2026-12-02
- Fingerprint `055d4ce4da0a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
