---
component: leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/SwiftUI/Snackbar.swift:Snackbar
name: Snackbar
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 82.3
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.5714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ConfigurationItemView.swift:ConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Main/ItemConfigurationView.swift:ItemConfigurationView
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/SwiftUI/SparkDivider.swift:SparkDivider
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/SwiftUI/RatingDisplayView.swift:RatingDisplayView
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconView.swift:IconView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 38fb371e207e
---

# Snackbar

[← all components](../../README.md) · 82.3 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Snackbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Snackbar"]{1.000, 0.800, 0.571, 0.500, 1.000, 1.000, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 4 of 4 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
self  accessibilityElement="contain"  ·  accessibilityIdentifier="(dynamic)"  ·  5 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Snackbar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Snackbar: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfigurationItemView +1 tied: [0.82, 0.57]
    SparkDivider: [0.71, 0.49]
    RatingDisplayView: [0.31, 0.67]
    IconView: [0.25, 0.45]
    SparkSpinner: [0.23, 0.54]
    SliderThumbProvider: [0.21, 0.10]
    SpinnerView: [0.18, 0.48]
    DividerView: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.25 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.27 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.27 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.28 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.28 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.28 | 1 | [SpinnerView](sparkcomponentspinner-spinnerview.md) |
| 0.29 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.29 | 1 | [SparkTabItemRenderer](sparkcomponenttab-sparktabitemrenderer.md) |
| 0.29 | 3 | [CheckboxProvider](../radix-ui-primitives/radix-ui-react-checkbox-checkboxprovider.md), [RadioProvider](../radix-ui-primitives/radix-ui-react-radio-group-radioprovider.md), [SwitchProvider](../radix-ui-primitives/radix-ui-react-switch-switchprovider.md) |
| 0.29 | 1 | [SparkProgressBar](sparkcomponentprogressbar-sparkprogressbar.md) |
| 0.31 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slider-page-page.md) |
| 0.31 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.31 | 1 | [ScrollAreaCorner](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareacorner.md) |
| 0.31 | 1 | [CommonGroup](sparkcomponentselectioncontrols-commongroup.md) |
| 0.31 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.31 | 1 | [SliderBubbleInput](../radix-ui-primitives/radix-ui-react-slider-sliderbubbleinput.md) |
| 0.32 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.32 | 1 | [TabsContent](../radix-ui-primitives/radix-ui-react-tabs-tabscontent.md) |
| 0.32 | 1 | [ProgressTrackerTrackView](sparkcomponentprogresstracker-progresstrackertrackview.md) |
| 0.32 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.32 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.32 | 1 | [Legend](../tailwindlabs-headlessui/headlessui-react-legend.md) |
| 0.32 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.32 | 1 | [MenuSection](../tailwindlabs-headlessui/headlessui-react-menusection.md) |
| 0.32 | 3 | [Layout.Content](../ant-design-ant-design/antd-layout-content.md), [Layout.Footer](../ant-design-ant-design/antd-layout-footer.md), [Layout.Header](../ant-design-ant-design/antd-layout-header.md) |
| 0.32 | 1 | [ToggleGroupItem](../radix-ui-primitives/radix-ui-react-toggle-group-togglegroupitem.md) |
| 0.33 | 1 | [ScrollAreaScrollbar](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareascrollbar.md) |
| 0.33 | 1 | [ScrollAreaThumb](../radix-ui-primitives/radix-ui-react-scroll-area-scrollareathumb.md) |
| 0.33 | 1 | [NavProgressBar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navprogressbar.md) |
| 0.33 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.33 | 1 | [PopoverGroup](../tailwindlabs-headlessui/headlessui-react-popovergroup.md) |
| 0.33 | 1 | [TabsList](../radix-ui-primitives/radix-ui-react-tabs-tabslist.md) |
| 0.33 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.33 | 1 | [AlertDialogPortal](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogportal.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Snackbar/Sources/Core/View/SwiftUI/Snackbar.swift`
- Read on 2026-12-04
- Fingerprint `38fb371e207e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
