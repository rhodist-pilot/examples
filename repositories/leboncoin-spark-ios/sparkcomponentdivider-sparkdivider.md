---
component: leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/SwiftUI/SparkDivider.swift:SparkDivider
name: SparkDivider
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 81.57
dimensions:
  accessibility: null
  api-design: 0.72
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.7381
  i18n: null
  performance: 1
  resilience: 0.6
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 1
findings: 7
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - element-access
  - input-defaults
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ItemConfigurationView.swift:ItemConfigurationView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/Deprecated/DividerView.swift:DividerView
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/SwiftUI/RatingDisplayView.swift:RatingDisplayView
  - ant-design/ant-design#components/layout/layout.tsx:Layout.Content
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: b9c3c7710719
---

# SparkDivider

[← all components](../../README.md) · 81.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkDivider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkDivider"]{1.000, 0.720, 0.738, 0.500, 1.000, 1.000, 1.000, 0.600, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 72% |
| Documentation | 0.10 | 70% | 5 of 6 | 74% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
self  accessibilityIdentifier="(dynamic)"  ·  accessibilityElement="combine"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkDivider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkDivider: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfigurationItemView +1 tied: [0.82, 0.67]
    DividerView: [0.34, 0.45]
    RatingDisplayView: [0.34, 0.85]
    Layout.Content +2 tied: [0.26, 0.46]
    Snackbar: [0.22, 0.10]
    SparkSegmentedGauge: [0.22, 0.12]
    SparkProgressBar: [0.18, 0.79]
    WaRelativeTime: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.22 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.22 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.24 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.25 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.25 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.26 | 1 | [SparkProgressBar](sparkcomponentprogressbar-sparkprogressbar.md) |
| 0.28 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.28 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.28 | 1 | [CommonGroup](sparkcomponentselectioncontrols-commongroup.md) |
| 0.28 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.29 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.29 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.29 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.29 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.29 | 1 | [ToggleGroupItem](../radix-ui-primitives/radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.30 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.30 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.30 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.30 | 4 | [AlertDialogPortal](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogportal.md), [ContextMenuPortal](../radix-ui-primitives/radix-ui-react-context-menu-contextmenuportal.md), [DropdownMenuPortal](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenuportal.md), [MenubarPortal](../radix-ui-primitives/radix-ui-react-menubar-menubarportal.md) |
| 0.30 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.30 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.30 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.30 | 1 | [DropdownMenuContent](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenucontent.md) |
| 0.30 | 1 | [MenubarMenu](../radix-ui-primitives/radix-ui-react-menubar-menubarmenu.md) |
| 0.30 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.30 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-react-tabpanel.md) |
| 0.30 | 1 | [RovingFocusGroup](../radix-ui-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) |
| 0.31 | 1 | [MenuItems](../tailwindlabs-headlessui/headlessui-react-menuitems.md) |
| 0.31 | 1 | [DialogPortal](../radix-ui-primitives/radix-ui-react-dialog-dialogportal.md) |
| 0.31 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.31 | 1 | [Table.Cell](../leboncoin-spark-web/spark-ui-components-table-cell.md) |
| 0.31 | 1 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Divider/Sources/Core/View/SwiftUI/SparkDivider.swift`
- Read on 2026-12-02
- Fingerprint `b9c3c7710719`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
