---
component: leboncoin/spark-ios#Modules/Components/Tab/Sources/Core/View/UIKit/Internal/TabSegmentUIControl.swift:TabSegmentUIControl
name: TabSegmentUIControl
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 74.35
dimensions:
  accessibility: 0.8
  api-design: 1
  code-quality: 0.9997
  composition: 0.625
  dependencies: 1
  documentation: 0.4
  i18n: 1
  performance: 1
  resilience: null
  security: 1
  testing: 0.6769
  token-compliance: 0.2629
  versioning: null
findings: 8
failing:
  - component-description
  - edge-case-coverage
  - image-name
  - interaction-tests
  - spacing-tokens
  - style-overrides
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/ProgressTracker/Sources/Core/View/UIKit/ProgressTrackerIndicatorUIControl.swift:ProgressTrackerIndicatorUIControl
  - leboncoin/spark-ios#Modules/Components/Slider/Sources/Core/Deprecated/Handle/View/SliderHandleUIControlDeprecated.swift:SliderHandleUIControlDeprecated
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/SparkUITextLink.swift:SparkUITextLink
  - rhodist-pilot/primitives#apps/ssr-testing/app/accessible-icon/page.tsx:Page
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-close.component.ts:NzModalClose
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 7847d350b404
---

# TabSegmentUIControl

[← all components](../../README.md) · 74.3 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabSegmentUIControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["TabSegmentUIControl"]{0.800, 0.263, 1.000, 0.400, 0.677, 1.000, 1.000, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 80% |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 26%, below threshold |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 3 of 5 | 40%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 68% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What it renders

10 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIControl       accessibilityElement="true"  ·  isSelected="(dynamic)"
├─ UIStackView  1 styles, 1 hardcoded
├─ UIView
├─ UIView
├─ UIStackView  1 styles, 1 hardcoded
├─ UIView
├─ UIView
├─ UIImageView
├─ UILabel
└─ UIView
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **UIControl** — Responds to pointer input but not to the keyboard.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TabSegmentUIControl
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabSegmentUIControl: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTrackerIndicatorUIControl: [0.82, 0.32]
    SliderHandleUIControlDeprecated: [0.82, 0.33]
    SparkUITextLink: [0.79, 0.52]
    Page: [0.61, 0.10]
    NzModalClose: [0.61, 0.65]
    SparkUIChip: [0.57, 0.47]
    Button · playground-vue: [0.21, 0.30]
    TextFieldAddonsUIView: [0.08, 0.45]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [ProgressTrackerIndicatorUIControl](spark-progresstrackerindicatoruicontrol.md) |
| 0.26 | 1 | [SliderHandleUIControlDeprecated](spark-sliderhandleuicontroldeprecated.md) |
| 0.26 | 1 | [SparkUITextLink](spark-sparkuitextlink.md) |
| 0.27 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.27 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.27 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.29 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.30 | 1 | [TextFieldAddonsUIView](spark-textfieldaddonsuiview.md) |
| 0.30 | 1 | [SparkUISwitch](spark-sparkuiswitch.md) |
| 0.30 | 1 | [CheckboxGroupUIView](spark-checkboxgroupuiview.md) |
| 0.30 | 1 | [ProgressTrackerAccessibilityUIControl](spark-progresstrackeraccessibilityuicontrol.md) |
| 0.31 | 1 | [CheckboxUIView](spark-checkboxuiview.md) |
| 0.31 | 1 | [SparkUICheckbox](spark-sparkuicheckbox.md) |
| 0.31 | 1 | [SparkUIRadioButton](spark-sparkuiradiobutton.md) |
| 0.32 | 1 | [MicroAnimationContentUIView](spark-microanimationcontentuiview.md) |
| 0.32 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.32 | 1 | [ContentView](spark-contentview.md) |
| 0.33 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.33 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.33 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.33 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.33 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.33 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.33 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.33 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.33 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.33 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.33 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.34 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.34 | 1 | [ToolbarDemo](../huntabyte-bits-ui/docs-toolbardemo.md) |
| 0.34 | 1 | [FileUploadComponentView](sparkdemo-fileuploadcomponentview.md) |
| 0.34 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.34 | 1 | [TextLinkUIView](spark-textlinkuiview.md) |
| 0.34 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.34 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.34 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.34 | 1 | [TabItemUIView](spark-tabitemuiview.md) |
| 0.34 | 1 | [ZoomableImageView](spark-zoomableimageview.md) |
| 0.34 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tab/Sources/Core/View/UIKit/Internal/TabSegmentUIControl.swift`
- Read on 2026-12-04
- Fingerprint `7847d350b404`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
