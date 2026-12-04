---
component: leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerUIControl.swift:ProgressTrackerUIControl
name: ProgressTrackerUIControl
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 87.65
dimensions:
  accessibility: 1
  api-design: 0.9833
  code-quality: 0.8892
  composition: 1
  dependencies: 1
  documentation: 0.5714
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 6
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - interaction-tests
  - small-files
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/View/UIKit/SparkUICard.swift:SparkUICard
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabUIView.swift:TabUIView
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift:ButtonMainUIView
  - react-component/tabs#es/TabNavList/AddButton.js:AddButton
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/UIKit/TextFieldAddonsUIView.swift:TextFieldAddonsUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: cc73bb369b7f
---

# ProgressTrackerUIControl

[← all components](../../README.md) · 87.7 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ProgressTrackerUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ProgressTrackerUIControl"]{1.000, 1.000, 0.983, 0.571, 0.415, 1.000, 0.889, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 98% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 89% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| File size | Code Quality | 34% | The component is small enough to read in one sitting. | The component is 699 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl  identifier="(dynamic)"  ·  value=""  ·  accessibilityElement="true"  ·  isSelected="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ProgressTrackerUIControl
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ProgressTrackerUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUICard: [0.82, 0.22]
    TabUIView: [0.52, 0.34]
    ButtonMainUIView: [0.48, 0.20]
    AddButton: [0.35, 0.10]
    TextFieldAddonsUIView: [0.32, 0.26]
    SparkUITab +1 tied: [0.24, 0.51]
    CheckboxUIView: [0.19, 0.24]
    SparkUIRadioButton: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.25 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.26 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.28 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.28 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.29 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.30 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.31 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.31 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.31 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.32 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.32 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.32 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.33 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.33 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.33 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.33 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.33 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.35 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.35 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.35 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.35 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.35 | 1 | [Badge](../leboncoin-spark-android/spark-badge.md) |
| 0.35 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.35 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.36 | 2 | [DialogTrigger](../radix-ui-primitives/radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](../radix-ui-primitives/radix-ui-react-popover-popovertrigger.md) |
| 0.36 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.36 | 1 | [SegmentedControlImpl](../leboncoin-spark-android/spark-segmentedcontrolimpl.md) |
| 0.36 | 1 | [TextEditorUIView](spark-texteditoruiview.md) |
| 0.36 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.37 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.37 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.37 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerUIControl.swift`
- Read on 2026-12-04
- Fingerprint `cc73bb369b7f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
