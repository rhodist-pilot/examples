---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift:OptionalEnumConfigurationItemView
name: OptionalEnumConfigurationItemView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 74.36
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.92
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - empty-state-handling
  - error-containment
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift:EnumConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ThemeConfigurationItemView.swift:ThemeConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorTokensConfigurationItemView.swift:ColorTokensConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonConfigurationView.swift:TextFieldCommonConfigurationView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: e7ac2ef6db45
---

# OptionalEnumConfigurationItemView

[← all components](../../README.md) · 74.4 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title OptionalEnumConfigurationItemView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["OptionalEnumConfigurationItemView"]{1.000, 0.667, 0.286, 0.920, 1.000, 1.000, 1.000, 0.000, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name, selectedValue, values. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: selectedValue (ref). |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
OptionalPickerConfigurationItemView
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [OptionalPickerConfigurationItemView](sparkdemo-optionalpickerconfigurationitemview.md) | — | 72.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComponentConfigurationView](sparkdemo-componentconfigurationview.md) | 70.6 |

## How it compares

```mermaid
quadrantChart
    title OptionalEnumConfigurationItemView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    OptionalEnumConfigurationItemView: [0.93, 0.50] radius: 8, color: #1a7f37
    EnumConfigurationItemView: [0.82, 0.52]
    ThemeConfigurationItemView: [0.50, 0.52]
    ColorSchemeConfigurationItemView: [0.22, 0.67]
    ColorTokensConfigurationItemView: [0.14, 0.45]
    TextFieldCommonConfigurationView: [0.13, 0.69]
    RangeCal +5 tied: [0.10, 0.10]
    AccordionDemoCustom: [0.08, 0.23]
    SparkCheckboxGroup +1 tied: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.12 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.22 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.25 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.25 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.26 | 6 | [RangeCal](../huntabyte-bits-ui/docs-rangecal.md), [RangeCalendarDemo](../huntabyte-bits-ui/docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](../huntabyte-bits-ui/docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](../huntabyte-bits-ui/docs-rangecalendardemomax.md), [RangeCalendarDemoMin](../huntabyte-bits-ui/docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](../huntabyte-bits-ui/docs-rangecalendardemominmax.md) |
| 0.27 | 1 | [AccordionDemoCustom](../huntabyte-bits-ui/docs-accordiondemocustom.md) |
| 0.27 | 2 | [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md), [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) |
| 0.28 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.28 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.28 | 1 | [FileUploadFilesConfigurationView](sparkdemo-fileuploadfilesconfigurationview.md) |
| 0.29 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.29 | 1 | [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) |
| 0.29 | 7 | [CalendarDemo](../huntabyte-bits-ui/docs-calendardemo.md), [CalendarDemoMax](../huntabyte-bits-ui/docs-calendardemomax.md), [CalendarDemoSelects](../huntabyte-bits-ui/docs-calendardemoselects.md), [PaginationDemo](../huntabyte-bits-ui/docs-paginationdemo.md), [PinInputDemo](../huntabyte-bits-ui/docs-pininputdemo.md), [RatingGroupDemo](../huntabyte-bits-ui/docs-ratinggroupdemo.md) and 1 more |
| 0.29 | 1 | [Projects](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.29 | 3 | [DateField](../huntabyte-bits-ui/docs-datefield.md), [TooltipDemoSingleton](../huntabyte-bits-ui/docs-tooltipdemosingleton.md), [TooltipDemoSingletonForceMount](../huntabyte-bits-ui/docs-tooltipdemosingletonforcemount.md) |
| 0.30 | 1 | [TooltipTetherRegistryTest](../sveltejs-kit/tests-tooltiptetherregistrytest.md) |
| 0.30 | 1 | [SelectDemoTransition](../huntabyte-bits-ui/docs-selectdemotransition.md) |
| 0.30 | 1 | [PresenceLayer](../huntabyte-bits-ui/bits-ui-presencelayer.md) |
| 0.31 | 1 | [CommandFlatScrollTest](../sveltejs-kit/tests-commandflatscrolltest.md) |
| 0.31 | 3 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift`
- Read on 2026-12-02
- Fingerprint `e7ac2ef6db45`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
