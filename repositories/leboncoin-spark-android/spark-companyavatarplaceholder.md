---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt:CompanyAvatarPlaceholder
name: CompanyAvatarPlaceholder
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 78.18
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.375
  i18n: null
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 0.8182
  versioning: null
findings: 10
failing:
  - border-tokens
  - component-description
  - composed-content
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/tokens/shapes/ShapeSample.kt:ShapeSample
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift:CheckboxControlUIView
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/bottomsheet/handle/DragHandle.kt:DragHandle
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/fileupload/PreviewFile.kt:PreviewFileIcon
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/SwiftUI/Deprecated/TextFieldViewInternal.swift:TextFieldViewInternal
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8e8cf745d90e
---

# CompanyAvatarPlaceholder

[← all components](../../README.md) · 78.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title CompanyAvatarPlaceholder
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["CompanyAvatarPlaceholder"]{1.000, 0.818, 0.750, 0.375, 0.860, 0.333, 1.000, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 4 of 5 | 82% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 7 | 38%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: shape. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Surface  3 styles
└─ Icon  1 styles
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [SparkAvatarCompany](spark-sparkavatarcompany.md) | 83.5 |

## How it compares

```mermaid
quadrantChart
    title CompanyAvatarPlaceholder
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CompanyAvatarPlaceholder: [0.93, 0.50] radius: 8, color: #1a7f37
    ShapeSample: [0.82, 0.10]
    CheckboxControlUIView: [0.73, 0.30]
    DragHandle: [0.53, 0.34]
    PreviewFileIcon: [0.40, 0.47]
    TextFieldViewInternal: [0.26, 0.21]
    ProgressTrackerTrackUIView: [0.14, 0.25]
    OnlineIndicator: [0.14, 0.52]
    TabBackgroundLineDeprecated: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [ShapeSample](spark-catalog-shapesample.md) |
| 0.20 | 1 | [CheckboxControlUIView](../leboncoin-spark-ios/spark-checkboxcontroluiview.md) |
| 0.20 | 1 | [DragHandle](spark-draghandle.md) |
| 0.21 | 1 | [PreviewFileIcon](spark-previewfileicon.md) |
| 0.21 | 1 | [TextFieldViewInternal](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldviewinternal.md) |
| 0.22 | 1 | [ProgressTrackerTrackUIView](../leboncoin-spark-ios/spark-progresstrackertrackuiview.md) |
| 0.22 | 1 | [OnlineIndicator](spark-onlineindicator.md) |
| 0.22 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.22 | 1 | [ColorItemShape](../leboncoin-spark-ios/sparkdemo-coloritemshape.md) |
| 0.22 | 1 | [IconUIView](../leboncoin-spark-ios/spark-iconuiview.md) |
| 0.22 | 1 | [Indicator](spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.22 | 2 | [CheckboxDemo](../huntabyte-bits-ui/docs-checkboxdemo.md), [LabelDemo](../huntabyte-bits-ui/docs-labeldemo.md) |
| 0.22 | 1 | [LabeledSwitchGroupExample](spark-catalog-labeledswitchgroupexample.md) |
| 0.22 | 3 | [BorderIllustrationView](../leboncoin-spark-ios/sparkdemo-borderillustrationview.md), [BorderRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-borderradiusillustrationview.md), [CornerRadiusIllustrationView](../leboncoin-spark-ios/sparkdemo-cornerradiusillustrationview.md) |
| 0.22 | 1 | [SwitchDemo](../huntabyte-bits-ui/docs-switchdemo.md) |
| 0.22 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |
| 0.22 | 1 | [SpinnerUIView](../leboncoin-spark-ios/spark-spinneruiview.md) |
| 0.23 | 1 | [ProgressBarMainUIViewDeprecated](../leboncoin-spark-ios/spark-progressbarmainuiviewdeprecated.md) |
| 0.23 | 1 | [DateTimePicker](../coderhaoxin-react-flatpickr/react-flatpickr-datetimepicker.md) |
| 0.23 | 1 | [RadioButtonToggleUIView](../leboncoin-spark-ios/spark-radiobuttontoggleuiview.md) |
| 0.23 | 1 | [SegmentedGaugeSegmentUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentuiview.md) |
| 0.23 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.23 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.23 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.23 | 1 | [ButtonUIImageView](../leboncoin-spark-ios/spark-buttonuiimageview.md) |
| 0.23 | 1 | [DismissableLayerBranch](../radix-ui-primitives/radix-ui-react-dismissable-layer-dismissablelayerbranch.md) |
| 0.23 | 1 | [CardHeading](spark-cardheading.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.24 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.24 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.24 | 1 | [RatingStarUIView](../leboncoin-spark-ios/spark-ratingstaruiview.md) |
| 0.24 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.24 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.24 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.24 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarCompany.kt`
- Read on 2026-12-02
- Fingerprint `8e8cf745d90e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
