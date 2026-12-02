---
component: leboncoin/spark-ios#Modules/Components/FileUpload/Sources/Core/Components/PreviewGroup/View/SparkFileUploadPreviewGroup.swift:SparkFileUploadPreviewGroup
name: SparkFileUploadPreviewGroup
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 68.68
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 1
  i18n: 0
  performance: 1
  resilience: 0
  security: 1
  testing: 0.54
  token-compliance: 0.4
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-naming
  - pluralization
  - spacing-tokens
  - style-overrides
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/Checkbox/View/SwiftUI/SparkCheckboxGroup.swift:SparkCheckboxGroup
  - leboncoin/spark-ios#Modules/Components/SelectionControls/Sources/Core/Components/RadioButton/View/SwiftUI/SparkRadioGroup.swift:SparkRadioGroup
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ThemeConfigurationItemView.swift:ThemeConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/PickerConfigurationItemView.swift:PickerConfigurationItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: b3ba28bfd087
---

# SparkFileUploadPreviewGroup

[← all components](../../README.md) · 68.7 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkFileUploadPreviewGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkFileUploadPreviewGroup"]{0.400, 0.800, 1.000, 0.540, 1.000, 1.000, 1.000, 0.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 40%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: files (ref). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkLazyVStack               accessibilityIdentifier="(dynamic)"  ·  1 styles
└─ ForEach
   └─ SparkFileUploadPreview  for each item
      └─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkFileUploadPreview | — | _not audited_ |
| [SparkLazyVStack](sparkcommon-sparklazyvstack.md) | — | 72.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [FileUploadComponentView](sparkdemo-fileuploadcomponentview.md) | 79.9 |
| [FileUploadPreviewGroupComponentView](sparkdemo-fileuploadpreviewgroupcomponentview.md) | 82.6 |

## How it compares

```mermaid
quadrantChart
    title SparkFileUploadPreviewGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkFileUploadPreviewGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ColorSchemeConfigurationItemView: [0.82, 0.90]
    SparkCheckboxGroup +1 tied: [0.78, 0.80]
    ThemeConfigurationItemView: [0.62, 0.68]
    PickerConfigurationItemView: [0.37, 0.52]
    SparkRatingInput: [0.27, 0.50]
    AlertDialog.Description +3 tied: [0.25, 0.65]
    AdaptativeStackIllustrationView: [0.10, 0.68]
    TextareaGroup.ClearButton: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.29 | 2 | [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md), [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) |
| 0.30 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.31 | 1 | [PickerConfigurationItemView](sparkdemo-pickerconfigurationitemview.md) |
| 0.31 | 1 | [SparkRatingInput](sparkcomponentrating-sparkratinginput.md) |
| 0.31 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.31 | 1 | [AdaptativeStackIllustrationView](sparkdemo-adaptativestackillustrationview.md) |
| 0.31 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.31 | 1 | [AccordionDemoCustom](../huntabyte-bits-ui/docs-accordiondemocustom.md) |
| 0.32 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.32 | 1 | [Popover.CloseButton](../leboncoin-spark-web/spark-ui-components-popover-closebutton.md) |
| 0.32 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.32 | 1 | [TagList](../acme-design-system/acmetag-taglist.md) |
| 0.32 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.32 | 1 | [FeatureTogglesView](sparkdemo-featuretogglesview.md) |
| 0.32 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.32 | 1 | [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) |
| 0.32 | 1 | [BorderView](sparkdemo-borderview.md) |
| 0.33 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.33 | 6 | [RangeCal](../huntabyte-bits-ui/docs-rangecal.md), [RangeCalendarDemo](../huntabyte-bits-ui/docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](../huntabyte-bits-ui/docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](../huntabyte-bits-ui/docs-rangecalendardemomax.md), [RangeCalendarDemoMin](../huntabyte-bits-ui/docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](../huntabyte-bits-ui/docs-rangecalendardemominmax.md) |
| 0.33 | 1 | [DropShadowView](sparkdemo-dropshadowview.md) |
| 0.33 | 9 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](../leboncoin-spark-web/spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md), [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) and 3 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/FileUpload/Sources/Core/Components/PreviewGroup/View/SparkFileUploadPreviewGroup.swift`
- Read on 2026-12-02
- Fingerprint `b3ba28bfd087`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
