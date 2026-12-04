---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabUIView.swift:TabUIView
name: TabUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 77.28
dimensions:
  accessibility: 1
  api-design: 0.9167
  code-quality: 0.9517
  composition: 1
  dependencies: 1
  documentation: 0.5714
  i18n: 0.6
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.6769
  token-compliance: 0.23
  versioning: 1
findings: 8
failing:
  - color-tokens
  - component-description
  - edge-case-coverage
  - input-defaults
  - interaction-tests
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/UIKit/TextFieldAddonsUIView.swift:TextFieldAddonsUIView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/UIKit/Public/SparkUITab.swift:SparkUITab
  - leboncoin/spark-ios#.claude/skills/spark-component-snapshots-testing/template/code/SparkUIXXX.swift:SparkUIXXX
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerUIControl.swift:ProgressTrackerUIControl
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkUIView.swift:TextLinkUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 3219ed2ee6a0
---

# TabUIView

[← all components](../../README.md) · 77.3 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["TabUIView"]{1.000, 0.230, 0.917, 0.571, 0.677, 1.000, 0.952, 1.000, 0.600, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 23%, below threshold |
| API Design | 0.10 | 70% | 4 of 5 | 92% |
| Documentation | 0.10 | 70% | 4 of 6 | 57%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 95% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What it renders

4 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl          text="(dynamic)"  ·  identifier="(dynamic)"  ·  accessibilityElement="false"
└─ UIScrollView    1 styles, 1 hardcoded
   ├─ UIView       1 styles, 1 hardcoded
   └─ UIStackView  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIScrollView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TabUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldAddonsUIView: [0.82, 0.31]
    SparkUITab +1 tied: [0.72, 0.90]
    ProgressTrackerUIControl: [0.60, 0.87]
    TextLinkUIView: [0.53, 0.33]
    CheckboxGroupUIView: [0.33, 0.58]
    ButtonMainUIView: [0.29, 0.20]
    SparkUICard: [0.08, 0.24]
    SparkUIRadioButton: [0.08, 0.60]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.24 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.25 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.26 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.29 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.29 | 1 | [ButtonMainUIView](spark-buttonmainuiview.md) |
| 0.32 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.32 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.32 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.32 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.33 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.33 | 1 | [SparkUISlider](spark-sparkuislider.md) |
| 0.34 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.34 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.34 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.35 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.35 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.35 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.35 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.36 | 1 | [SparkUIButton](spark-sparkuibutton.md) |
| 0.36 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.36 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.37 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.37 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.37 | 1 | [Surface](../leboncoin-spark-android/spark-core-surface.md) |
| 0.37 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.37 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.37 | 1 | [TabItemViewDeprecated](sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.37 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.37 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.37 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.37 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.38 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.38 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.38 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.38 | 1 | [TextFieldClearButton](sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.38 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.38 | 1 | [TabSegmentUIControl](spark-tabsegmentuicontrol.md) |
| 0.38 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabUIView.swift`
- Read on 2026-12-04
- Fingerprint `3219ed2ee6a0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
