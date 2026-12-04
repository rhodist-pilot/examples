---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift:ButtonMainUIView
name: ButtonMainUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 68.85
dimensions:
  accessibility: 0.8
  api-design: 0.75
  code-quality: 0.9875
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.4154
  token-compliance: 0.176
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - border-tokens
  - color-tokens
  - edge-case-coverage
  - image-name
  - input-defaults
  - interaction-tests
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/View/UIKit/SparkUICard.swift:SparkUICard
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerUIControl.swift:ProgressTrackerUIControl
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/Addons/View/UIKit/TextFieldAddonsUIView.swift:TextFieldAddonsUIView
  - leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/Deprecated/UIKit/TabUIView.swift:TabUIView
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxUIView.swift:CheckboxUIView
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 438dcf04bb0c
---

# ButtonMainUIView

[← all components](../../README.md) · 68.8 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ButtonMainUIView
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ButtonMainUIView"]{0.800, 0.176, 0.750, 0.786, 0.415, 1.000, 0.988, 1.000, 0.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 80% |
| Design Token Compliance | 0.12 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 99% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Boolean inputs | API Design | 0% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isEnabled / isSelected / isHighlighted / isAnimated. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl       accessibilityElement="true"  ·  2 styles, 2 hardcoded
└─ UIImageView  1 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIControl** — 2 hardcoded style values that could come from design tokens.
- (~) **UIImageView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ButtonUIView](spark-buttonuiview.md) | 63.2 |

## How it compares

```mermaid
quadrantChart
    title ButtonMainUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonMainUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUICard: [0.82, 0.52]
    ProgressTrackerUIControl: [0.69, 0.90]
    TextFieldAddonsUIView: [0.46, 0.57]
    TabUIView: [0.38, 0.68]
    CheckboxUIView: [0.32, 0.55]
    AddButton: [0.24, 0.36]
    TextLinkUIView: [0.15, 0.58]
    SparkUIChip: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkUICard](spark-sparkuicard.md) |
| 0.26 | 1 | [ProgressTrackerUIControl](spark-progresstrackeruicontrol.md) |
| 0.28 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.29 | 1 | [TabUIView](spark-tabuiview.md) |
| 0.30 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.30 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.31 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.32 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.33 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.33 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.33 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.33 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.33 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.34 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.34 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.35 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.35 | 1 | [SparkUIButton](spark-sparkuibutton.md) |
| 0.35 | 1 | [TextFieldUIView](spark-textfielduiview.md) |
| 0.35 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.35 | 2 | [FloatingActionButton](../leboncoin-spark-android/spark-floatingactionbutton.md), [SmallFloatingActionButton](../leboncoin-spark-android/spark-smallfloatingactionbutton.md) |
| 0.35 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.36 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.36 | 2 | [SparkUITab](spark-sparkuitab.md), [SparkUIXXX](spark-snapshots-testing-template-code-sparkuixxx-5040afc4-sparkuixxx.md) |
| 0.36 | 1 | [LargeFloatingActionButton](../leboncoin-spark-android/spark-largefloatingactionbutton.md) |
| 0.36 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.36 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.36 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.36 | 1 | [ChipUIView](spark-chipuiview.md) |
| 0.36 | 1 | [IconButton](../leboncoin-spark-android/spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.36 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.37 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.37 | 1 | [SparkTag](../leboncoin-spark-android/spark-sparktag.md) |
| 0.37 | 3 | [TagFilled](../leboncoin-spark-android/spark-tagfilled.md), [TagOutlined](../leboncoin-spark-android/spark-tagoutlined.md), [TagTinted](../leboncoin-spark-android/spark-tagtinted.md) |
| 0.37 | 2 | [SegmentedGauge](../leboncoin-spark-android/spark-segmentedgauge.md), [SegmentedGaugeShort](../leboncoin-spark-android/spark-segmentedgaugeshort.md) |
| 0.37 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift`
- Read on 2026-12-04
- Fingerprint `438dcf04bb0c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
