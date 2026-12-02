---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabView.swift:TabView
name: TabView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 76.68
dimensions:
  accessibility: null
  api-design: 0.7667
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0
  performance: 1
  resilience: 0.3
  security: 1
  testing: 0.88
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - input-defaults
  - input-documentation
  - input-naming
  - pluralization
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerView.swift:ProgressTrackerView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/TextField/Common/Configuration/TextFieldCommonConfigurationView.swift:TextFieldCommonConfigurationView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ThemeConfigurationItemView.swift:ThemeConfigurationItemView
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/Deprecated/ProgressBarView.swift:ProgressBarView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/EnumConfigurationItemView.swift:OptionalEnumConfigurationItemView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: b77053409d91
---

# TabView

[← all components](../../README.md) · 76.7 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TabView"]{1.000, 0.767, 0.286, 0.880, 1.000, 1.000, 1.000, 0.000, 0.300, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 77% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 88% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 30%, below threshold |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: content, icons, intent, selectedIndex, tabSize, theme, titles. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: selectedIndex (ref). |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
TabApportionsSizeViewDeprecated  when containerViewModel.apportionsSegmentWidthsByContent is true
TabEqualSizeViewDeprecated       when containerViewModel.apportionsSegmentWidthsByContent is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [TabApportionsSizeViewDeprecated](sparkcomponenttab-tabapportionssizeviewdeprecated.md) | — | 81.7 |
| [TabEqualSizeViewDeprecated](sparkcomponenttab-tabequalsizeviewdeprecated.md) | — | 81.7 |

## How it compares

```mermaid
quadrantChart
    title TabView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabView: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTrackerView: [0.82, 0.38]
    TextFieldCommonConfigurationView: [0.67, 0.87]
    ThemeConfigurationItemView: [0.65, 0.47]
    ProgressBarView: [0.60, 0.90]
    OptionalEnumConfigurationItemView: [0.41, 0.41]
    EnumConfigurationItemView: [0.41, 0.47]
    ColorSchemeConfigurationItemView: [0.20, 0.82]
    TabSingleItemDeprecated: [0.08, 0.79]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [ProgressTrackerView](sparkcomponentprogresstracker-progresstrackerview.md) |
| 0.25 | 1 | [TextFieldCommonConfigurationView](sparkdemo-textfieldcommonconfigurationview.md) |
| 0.25 | 1 | [ThemeConfigurationItemView](sparkdemo-themeconfigurationitemview.md) |
| 0.26 | 1 | [ProgressBarView](sparkcomponentprogressbar-progressbarview.md) |
| 0.28 | 1 | [OptionalEnumConfigurationItemView](sparkdemo-optionalenumconfigurationitemview.md) |
| 0.28 | 1 | [EnumConfigurationItemView](sparkdemo-enumconfigurationitemview.md) |
| 0.30 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.32 | 1 | [TabSingleItemDeprecated](sparkcomponenttab-tabsingleitemdeprecated.md) |
| 0.32 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.32 | 1 | [RadioButtonGroupView](sparkcomponentradiobutton-radiobuttongroupview.md) |
| 0.32 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.33 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.33 | 1 | [AccordionDemoCustom](../huntabyte-bits-ui/docs-accordiondemocustom.md) |
| 0.33 | 1 | [ComponentViewable](sparkdemo-componentviewable.md) |
| 0.34 | 6 | [RangeCal](../huntabyte-bits-ui/docs-rangecal.md), [RangeCalendarDemo](../huntabyte-bits-ui/docs-rangecalendardemo.md), [RangeCalendarDemoExcludeDisabled](../huntabyte-bits-ui/docs-rangecalendardemoexcludedisabled.md), [RangeCalendarDemoMax](../huntabyte-bits-ui/docs-rangecalendardemomax.md), [RangeCalendarDemoMin](../huntabyte-bits-ui/docs-rangecalendardemomin.md), [RangeCalendarDemoMinMax](../huntabyte-bits-ui/docs-rangecalendardemominmax.md) |
| 0.34 | 1 | [Popover](../leboncoin-spark-web/spark-ui-components-packages-components-src-tabs-tabspopoverabstraction-popover.md) |
| 0.35 | 1 | [ScrollAreaScrollbar](../huntabyte-bits-ui/bits-ui-scrollareascrollbar.md) |
| 0.35 | 1 | [Slot](../leboncoin-spark-web/spark-ui-components-slot.md) |
| 0.35 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.36 | 1 | [Projects](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-projects-projects.md) |
| 0.36 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.36 | 1 | [AccordionSingleForceMountTest](../sveltejs-kit/tests-accordionsingleforcemounttest.md) |
| 0.36 | 2 | [Badge](../leboncoin-spark-web/spark-ui-components-badge.md), [Kbd](../leboncoin-spark-web/spark-ui-components-kbd.md) |
| 0.36 | 1 | [CalendarSpreadPropsTest](../sveltejs-kit/tests-calendarspreadpropstest.md) |
| 0.36 | 1 | [PresenceLayer](../huntabyte-bits-ui/bits-ui-presencelayer.md) |
| 0.36 | 1 | [HomeSelect](../huntabyte-bits-ui/docs-homeselect.md) |
| 0.36 | 5 | [CalendarDemo](../huntabyte-bits-ui/docs-calendardemo.md), [CalendarDemoMax](../huntabyte-bits-ui/docs-calendardemomax.md), [CalendarDemoSelects](../huntabyte-bits-ui/docs-calendardemoselects.md), [PaginationDemo](../huntabyte-bits-ui/docs-paginationdemo.md), [PinInputDemo](../huntabyte-bits-ui/docs-pininputdemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/Deprecated/SwiftUI/TabView.swift`
- Read on 2026-12-02
- Fingerprint `b77053409d91`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
