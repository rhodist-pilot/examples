---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonContentSideConfigurationView.swift:TextFieldCommonContentSideConfigurationView
name: TextFieldCommonContentSideConfigurationView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.14
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - component-description
  - composed-content
  - empty-state-handling
  - error-containment
  - input-documentation
  - input-naming
  - pluralization
  - style-overrides
  - translatable-text
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/FeatureToggle/View/FeatureTogglesView.swift:FeatureTogglesView
  - leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/PreviewGroup/View/SparkFileUploadPreviewGroup.swift:SparkFileUploadPreviewGroup
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonConfigurationView.swift:TextFieldCommonConfigurationView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/FileUpload/Common/Configuration/FileUploadFilesConfigurationView.swift:FileUploadFilesConfigurationView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Border/BorderView.swift:BorderView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: ac4fd7738bcc
---

# TextFieldCommonContentSideConfigurationView

[← all components](../../README.md) · 79.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextFieldCommonContentSideConfigurationView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TextFieldCommonContentSideConfigurationView"]{1.000, 0.833, 0.286, 0.920, 1.000, 1.000, 1.000, 0.000, 0.500, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: configuration, framework, id. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: configuration (ref). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

34 elements, nested 3 deep: 0 interactive, 9 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ForEach
├─ contentSide                     for each item
│  ├─ case
│  ├─ self
│  ├─ case
│  └─ self
├─ contentSide                     for each item
│  ├─ case
│  ├─ self
│  ├─ case
│  └─ self
└─ Section                         text from computed  ·  for each item
   ├─ EnumConfigurationItemView
   └─ EnumConfigurationItemView    when framework.isUIKit is true
ForEach                            when framework.isSwiftUI is true
├─ contentSide                     for each item
│  ├─ case
│  ├─ self
│  ├─ case
│  └─ self
├─ contentSide                     for each item
│  ├─ case
│  ├─ self
│  ├─ case
│  └─ self
├─ contentSide                     for each item
│  ├─ case
│  ├─ self
│  ├─ case
│  └─ self
└─ Section                         text from computed  ·  for each item
   ├─ EnumConfigurationItemView
   ├─ ToggleConfigurationItemView
   └─ ToggleConfigurationItemView
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **contentSide** — Rhodist could not tell what kind of element \<contentSide> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **contentSide** — Rhodist could not tell what kind of element \<contentSide> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **contentSide** — Rhodist could not tell what kind of element \<contentSide> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **contentSide** — Rhodist could not tell what kind of element \<contentSide> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **contentSide** — Rhodist could not tell what kind of element \<contentSide> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **case** — Rhodist could not tell what kind of element \<case> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) | — | 75.9 |
| [ToggleConfigurationItemView](sparkdemo-toggleconfigurationitemview.md) | — | 78.8 |

## How it compares

```mermaid
quadrantChart
    title TextFieldCommonContentSideConfigurationView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldCommonContentSideConfigurationView: [0.93, 0.50] radius: 8, color: #1a7f37
    FeatureTogglesView: [0.82, 0.29]
    SparkFileUploadPreviewGroup: [0.58, 0.10]
    TextFieldCommonConfigurationView: [0.57, 0.76]
    FileUploadFilesConfigurationView: [0.46, 0.55]
    BorderView: [0.36, 0.29]
    PickerConfigurationItemView: [0.28, 0.13]
    SparkCheckboxGroup +1 tied: [0.18, 0.56]
    TypographyView: [0.08, 0.28]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [FeatureTogglesView](sparkdemo-featuretogglesview.md) |
| 0.34 | 1 | [SparkFileUploadPreviewGroup](sparkcomponentfileupload-sparkfileuploadpreviewgroup.md) |
| 0.34 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.35 | 1 | [FileUploadFilesConfigurationView](sparkdemo-fileuploadfilesconfigurationview.md) |
| 0.36 | 1 | [BorderView](sparkdemo-borderview.md) |
| 0.37 | 1 | [PickerConfigurationItemView](sparkdemo-pickerconfigurationitemview.md) |
| 0.37 | 2 | [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md), [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) |
| 0.38 | 1 | [TypographyView](sparkdemo-typographyview.md) |
| 0.38 | 1 | [OptionalPickerConfigurationItemView](sparkdemo-optionalpickerconfigurationitemview.md) |
| 0.39 | 1 | [SwitchView](sparkcomponentswitch-switchview.md) |
| 0.39 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.40 | 1 | [DropShadowView](sparkdemo-dropshadowview.md) |
| 0.40 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.40 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.40 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.40 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.41 | 1 | [SparkDotsIndicator](sparkcomponentdotsindicator-sparkdotsindicator.md) |
| 0.41 | 3 | [DimsView](sparkdemo-dimsview.md), [ElevationView](sparkdemo-elevationview.md), [LayoutView](sparkdemo-layoutview.md) |
| 0.41 | 1 | [FileUploadComponentsView](sparkdemo-fileuploadcomponentsview.md) |
| 0.41 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.42 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.42 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.42 | 1 | [FormField.StateMessage](../leboncoin-spark-web/spark-ui-components-formfield-statemessage.md) |
| 0.42 | 1 | [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) |
| 0.42 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.42 | 1 | [Legend](../vendor-chart-kit/vendor-chart-kit-legend.md) |
| 0.42 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.43 | 1 | [AccordionDemoCustom](../huntabyte-bits-ui/docs-accordiondemocustom.md) |
| 0.43 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.43 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.43 | 1 | [ComponentsView](sparkdemo-componentsview.md) |
| 0.43 | 1 | [SparkSegmentedControl](sparkcomponentsegmentedcontrol-sparksegmentedcontrol.md) |
| 0.43 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.43 | 1 | [ColorView](sparkdemo-colorview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonContentSideConfigurationView.swift`
- Read on 2026-12-02
- Fingerprint `ac4fd7738bcc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
