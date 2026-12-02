---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabSingleItemDeprecated.swift:TabSingleItemDeprecated
name: TabSingleItemDeprecated
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 84.03
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - input-naming
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarView.swift:ProgressBarView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonConfigurationView.swift:TextFieldCommonConfigurationView
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerView.swift:ProgressTrackerView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorTokensConfigurationItemView.swift:ColorTokensConfigurationItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 89f566b5c0a5
---

# TabSingleItemDeprecated

[← all components](../../README.md) · 84.0 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabSingleItemDeprecated
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["TabSingleItemDeprecated"]{1.000, 0.800, 0.286, 0.880, 1.000, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, index, intent, proxy, selectedIndex. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: selectedIndex (ref). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TabItemViewDeprecated  disabled="(dynamic)"  ·  accessibilityIdentifier="(dynamic)"
└─ withAnimation
   └─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **withAnimation** — Rhodist could not tell what kind of element \<withAnimation> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) | — | 69.8 |

## How it compares

```mermaid
quadrantChart
    title TabSingleItemDeprecated
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabSingleItemDeprecated: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressBarView: [0.82, 0.58]
    ColorSchemeConfigurationItemView: [0.33, 0.52]
    TextFieldCommonConfigurationView: [0.19, 0.56]
    ProgressTrackerView: [0.15, 0.18]
    ColorTokensConfigurationItemView: [0.11, 0.10]
    AlertDialog.Description +3 tied: [0.10, 0.21]
    TextareaGroup.ClearButton: [0.09, 0.22]
    Popover: [0.08, 0.48]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.26 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.27 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.28 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.28 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.29 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.29 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.29 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.29 | 1 | [Combobox.Disclosure](../leboncoin-spark-web/spark-ui-components-combobox-disclosure.md) |
| 0.30 | 1 | [Popover.CloseButton](../leboncoin-spark-web/spark-ui-components-popover-closebutton.md) |
| 0.31 | 15 | [AlertDialog.Overlay](../leboncoin-spark-web/spark-ui-components-alertdialog-overlay.md), [AlertDialog.Title](../leboncoin-spark-web/spark-ui-components-alertdialog-title.md), [Chip.LeadingIcon](../leboncoin-spark-web/spark-ui-components-chip-leadingicon.md), [Chip.TrailingIcon](../leboncoin-spark-web/spark-ui-components-chip-trailingicon.md), [Dialog.Overlay](../leboncoin-spark-web/spark-ui-components-dialog-overlay.md), [Dialog.Title](../leboncoin-spark-web/spark-ui-components-dialog-title.md) and 9 more |
| 0.31 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.31 | 1 | [InputAddon](../leboncoin-spark-web/spark-ui-components-inputaddon.md) |
| 0.31 | 2 | [Badge](../leboncoin-spark-web/spark-ui-components-badge.md), [Kbd](../leboncoin-spark-web/spark-ui-components-kbd.md) |
| 0.31 | 1 | [Slot](../leboncoin-spark-web/spark-ui-components-slot.md) |
| 0.31 | 2 | [ProgressTrackerHorizontalView](sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.31 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.32 | 1 | [TabView](sparkcomponenttab-tabview.md) |
| 0.32 | 1 | [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) |
| 0.32 | 2 | [SparkCheckboxGroup](sparkcomponentselectioncontrols-sparkcheckboxgroup.md), [SparkRadioGroup](sparkcomponentselectioncontrols-sparkradiogroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 15. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabSingleItemDeprecated.swift`
- Read on 2026-12-02
- Fingerprint `89f566b5c0a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
