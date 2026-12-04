---
component: leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerHorizontalView.swift:ProgressTrackerHorizontalView
name: ProgressTrackerHorizontalView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 77.59
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9667
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: null
findings: 8
failing:
  - accessibility-tests
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - input-naming
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerVerticalView.swift:ProgressTrackerVerticalView
  - leboncoin/spark-web#packages/components/src/input/InputLeadingAddon.tsx:InputGroup.LeadingAddon
  - leboncoin/spark-web#packages/components/src/input/InputTrailingAddon.tsx:InputGroup.TrailingAddon
  - leboncoin/spark-web#packages/components/src/dropdown/DropdownDivider.tsx:Dropdown.Divider
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/ColorSchemeConfigurationItemView.swift:ColorSchemeConfigurationItemView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 2e75ce6626d4
---

# ProgressTrackerHorizontalView

[← all components](../../README.md) · 77.6 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ProgressTrackerHorizontalView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["ProgressTrackerHorizontalView"]{1.000, 0.800, 0.286, 0.540, 1.000, 0.967, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 2 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 97% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: currentPageIndex. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: currentPageIndex (ref). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ZStack   1 styles
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ProgressTrackerHorizontalView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ProgressTrackerHorizontalView +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    InputGroup.LeadingAddon +1 tied: [0.82, 0.48]
    Dropdown.Divider: [0.44, 0.47]
    ColorSchemeConfigurationItemView: [0.37, 0.58]
    Stepper.Input: [0.35, 0.44]
    SegmentedGauge.Track: [0.33, 0.49]
    OnlineIndicator: [0.17, 0.49]
    HomeSwitch: [0.16, 0.33]
    Home · playground-react +2 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ProgressTrackerVerticalView](sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.21 | 2 | [InputGroup.LeadingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingaddon.md), [InputGroup.TrailingAddon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingaddon.md) |
| 0.23 | 1 | [Dropdown.Divider](../leboncoin-spark-web/spark-ui-components-dropdown-divider.md) |
| 0.24 | 1 | [ColorSchemeConfigurationItemView](sparkdemo-colorschemeconfigurationitemview.md) |
| 0.24 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.24 | 1 | [SegmentedGauge.Track](../leboncoin-spark-web/spark-ui-components-segmentedgauge-track.md) |
| 0.25 | 1 | [OnlineIndicator](../leboncoin-spark-android/spark-onlineindicator.md) |
| 0.25 | 1 | [HomeSwitch](../huntabyte-bits-ui/docs-homeswitch.md) |
| 0.26 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.26 | 4 | [AlertDialog.Description](../leboncoin-spark-web/spark-ui-components-alertdialog-description.md), [CheckboxIndicator](../leboncoin-spark-web/spark-ui-components-checkboxindicator.md), [Dialog.Description](../leboncoin-spark-web/spark-ui-components-dialog-description.md), [Drawer.Description](../leboncoin-spark-web/spark-ui-components-drawer-description.md) |
| 0.26 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.26 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.26 | 1 | [ProgressBarContentViewDeprecated](sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.26 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.26 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.26 | 1 | [TextareaGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-textareagroup-clearbutton.md) |
| 0.27 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.27 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.27 | 1 | [ColorTokensConfigurationItemView](sparkdemo-colortokensconfigurationitemview.md) |
| 0.27 | 1 | [RatingDisplayStar](../leboncoin-spark-web/spark-ui-components-ratingdisplaystar.md) |
| 0.27 | 1 | [SegmentedGauge.Segment](../leboncoin-spark-web/spark-ui-components-segmentedgauge-segment.md) |
| 0.27 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.27 | 2 | [Popover.Anchor](../leboncoin-spark-web/spark-ui-components-popover-anchor.md), [Popover.Trigger](../leboncoin-spark-web/spark-ui-components-popover-trigger.md) |
| 0.27 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.27 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.27 | 1 | [Popover.Content](../leboncoin-spark-web/spark-ui-components-popover-content.md) |
| 0.27 | 1 | [ScrollAreaViewport](../huntabyte-bits-ui/bits-ui-scrollareaviewport.md) |
| 0.27 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.28 | 1 | [Accordion.ItemHeader](../leboncoin-spark-web/spark-ui-components-accordion-itemheader.md) |
| 0.28 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/ProgressTracker/Sources/Core/View/SwiftUI/ProgressTrackerHorizontalView.swift`
- Read on 2026-12-04
- Fingerprint `2e75ce6626d4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
