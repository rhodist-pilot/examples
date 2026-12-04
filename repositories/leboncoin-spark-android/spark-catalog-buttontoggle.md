---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/ButtonsExamples.kt:ButtonToggle
name: ButtonToggle
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: 5.1.0
score: 69.62
dimensions:
  accessibility: 1
  api-design: 0.9286
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/ButtonsConfigurator.kt:ConfiguredButton
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/buttons/IconButtonsConfigurator.kt:ConfiguredIconButton
  - tusen-ai/naive-ui#src/carousel/src/CarouselArrow.tsx:CarouselArrow
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/NavigationRailItem.kt:NavigationRailItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/iconbuttons/IconButtonStyleMapper.kt:RouteToRebrandedIconButton
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: f39e5eb2f693
---

# ButtonToggle

[← all components](../../README.md) · 69.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title ButtonToggle
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ButtonToggle"]{1.000, 1.000, 0.929, 0.071, 0.000, 0.000, 1.000, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 3 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 93% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 0%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, text, enabled, icon, iconSide, isLoading. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).

## What it renders

3 elements, nested 2 deep: 2 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Box
├─ ButtonOutlined  when isToggled is false  ·  clickable  ·  disabled="(dynamic)"
└─ ButtonFilled    when isToggled is true  ·  clickable  ·  disabled="(dynamic)"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **ButtonOutlined** — Interactive, with no accessible name.
- (!) **ButtonFilled** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ButtonFilled](spark-buttonfilled.md) | — | 93.2 |
| [ButtonOutlined](spark-buttonoutlined.md) | — | 83.8 |

## How it compares

```mermaid
quadrantChart
    title ButtonToggle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ButtonToggle: [0.93, 0.50] radius: 8, color: #1a7f37
    ConfiguredButton: [0.82, 0.43]
    ConfiguredIconButton: [0.54, 0.43]
    CarouselArrow: [0.54, 0.41]
    NavigationRailItem: [0.40, 0.90]
    RouteToRebrandedIconButton: [0.35, 0.76]
    RatingInput: [0.18, 0.71]
    FileUploadMultipleSamples: [0.14, 0.71]
    SingleContent: [0.08, 0.17]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [ConfiguredButton](spark-catalog-configuredbutton.md) |
| 0.36 | 1 | [ConfiguredIconButton](spark-catalog-configurediconbutton.md) |
| 0.36 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.36 | 1 | [NavigationRailItem](spark-navigationrailitem.md) |
| 0.36 | 1 | [RouteToRebrandedIconButton](spark-routetorebrandediconbutton.md) |
| 0.37 | 1 | [RatingInput](spark-ratinginput.md) |
| 0.37 | 1 | [FileUploadMultipleSamples](spark-fileuploadmultiplesamples.md) |
| 0.37 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.37 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.37 | 1 | [FileUploadWrapperSamples](spark-fileuploadwrappersamples.md) |
| 0.37 | 1 | [ComponentItemWidthPreview](spark-catalog-componentitemwidthpreview.md) |
| 0.37 | 1 | [IconButton](spark-spark-components-stepper-internal-iconbutton-80c85e91-iconbutton.md) |
| 0.37 | 1 | [ConfiguredChip](spark-catalog-configuredchip.md) |
| 0.37 | 1 | [SlotTextArea](../ant-design-x/ant-design-x-slottextarea.md) |
| 0.38 | 3 | [IconButtonFilled](spark-iconbuttonfilled.md), [IconButtonOutlined](spark-iconbuttonoutlined.md), [IconButtonTinted](spark-iconbuttontinted.md) |
| 0.38 | 1 | [ExpandTrigger](../tusen-ai-naive-ui/naive-ui-expandtrigger.md) |
| 0.38 | 2 | [IconButtonContrast](spark-iconbuttoncontrast.md), [IconButtonGhost](spark-iconbuttonghost.md) |
| 0.38 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.38 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.38 | 2 | [ButtonIntentScenario](spark-catalog-buttonintentscenario.md), [ButtonLoadingScenario](spark-catalog-buttonloadingscenario.md) |
| 0.38 | 1 | [OutlinedBorderContainerBox](spark-outlinedbordercontainerbox.md) |
| 0.38 | 1 | [SegmentWrapper](spark-segmentwrapper.md) |
| 0.38 | 2 | [RadioButton](spark-radiobutton.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.38 | 2 | [Checkbox](spark-checkbox.md), [Standalone · spark](spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.38 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.38 | 1 | [DotsIndicatorDot](../leboncoin-spark-ios/sparkcomponentdotsindicator-dotsindicatordot.md) |
| 0.38 | 1 | [Surface](spark-core-surface.md) |
| 0.38 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.38 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.39 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.39 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.39 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.39 | 1 | [SparkButtonContrast](spark-sparkbuttoncontrast.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/buttons/ButtonsExamples.kt`
- Read on 2026-12-04
- Fingerprint `f39e5eb2f693`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
