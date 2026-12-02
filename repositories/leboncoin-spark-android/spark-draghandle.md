---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
name: DragHandle
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 69.6
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.375
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.5
  versioning: null
findings: 10
failing:
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-documentation
  - rtl-layout-awareness
  - spacing-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/segmentedcontrol/SegmentedControlDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:SparkBadge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt:CompanyAvatarPlaceholder
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/toggles/CheckBox.kt:CheckboxCardStates
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/Container/ProgressBarContainerUIView.swift:ProgressBarContainerUIView
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 39a75ec0b210
---

# DragHandle

[← all components](../../README.md) · 69.6 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title DragHandle
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["DragHandle"]{0.500, 1.000, 0.375, 0.860, 0.333, 1.000, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 4 of 6 | 50%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modifier, color. |
| Right-to-left layout | Internationalization | 0% | Every directional style follows the direction of the text. | Replace the 2 physical directional propert(ies) with logical equivalents (inline-start, inline-end), which follow text direction automatically. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface  4 styles
└─ Box
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [BottomSheetScaffold](spark-bottomsheetscaffold.md) | 70.0 |

## How it compares

```mermaid
quadrantChart
    title DragHandle
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DragHandle: [0.93, 0.50] radius: 8, color: #1a7f37
    Indicator · spark: [0.82, 0.53]
    SparkBadge: [0.55, 0.60]
    CompanyAvatarPlaceholder: [0.35, 0.75]
    CheckboxCardStates: [0.24, 0.57]
    ProgressBarContainerUIView: [0.18, 0.77]
    CheckboxControlUIView: [0.16, 0.44]
    SparkUISpinner: [0.16, 0.54]
    IconUIView: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [Indicator · spark](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.19 | 1 | [SparkBadge](spark-sparkbadge.md) |
| 0.20 | 1 | [CompanyAvatarPlaceholder](spark-companyavatarplaceholder.md) |
| 0.21 | 1 | [CheckboxCardStates](spark-checkboxcardstates.md) |
| 0.22 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.22 | 1 | [CheckboxControlUIView](../leboncoin-spark-ios/spark-checkboxcontroluiview.md) |
| 0.22 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.23 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.23 | 1 | [ShapeSample](spark-catalog-shapesample.md) |
| 0.23 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.23 | 2 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](spark-catalog-labeledradiobuttongroupexample.md) |
| 0.23 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.23 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.23 | 2 | [ButtonSample](spark-buttonsample.md), [RatingsScenario](spark-catalog-ratingsscenario.md) |
| 0.23 | 1 | [Cell](spark-cell.md) |
| 0.23 | 1 | [RatingFull](spark-catalog-ratingfull.md) |
| 0.24 | 1 | [RatingDisplayUIView](../leboncoin-spark-ios/spark-ratingdisplayuiview.md) |
| 0.24 | 1 | [SpinnerUIView](../leboncoin-spark-ios/spark-spinneruiview.md) |
| 0.24 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.24 | 1 | [CatalogTabBar](spark-catalog-catalogtabbar.md) |
| 0.25 | 1 | [SparkCard](spark-sparkcard.md) |
| 0.25 | 1 | [ProgressBarMainUIViewDeprecated](../leboncoin-spark-ios/spark-progressbarmainuiviewdeprecated.md) |
| 0.25 | 1 | [ConfigedSegmentedControl](spark-catalog-configedsegmentedcontrol.md) |
| 0.25 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.25 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.25 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.25 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.25 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.26 | 1 | [BaseSparkTag](spark-basesparktag.md) |
| 0.26 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.26 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.26 | 1 | [RadioButtonToggleUIView](../leboncoin-spark-ios/spark-radiobuttontoggleuiview.md) |
| 0.26 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.26 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.26 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.26 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.26 | 1 | [RatingDisplaySample](spark-catalog-ratingdisplaysample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt`
- Read on 2026-12-02
- Fingerprint `39a75ec0b210`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
