---
component: leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/StarUIView.swift:StarUIView
name: StarUIView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 74.14
dimensions:
  accessibility: null
  api-design: 0.95
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7143
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.92
  token-compliance: 0.184
  versioning: 1
findings: 6
failing:
  - border-tokens
  - color-tokens
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Cell
  - leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/UIKit/AdaptiveUIStackView.swift:SparkAdaptiveUIStackView
  - leboncoin/spark-ios#Modules/Components/RadioButton/Sources/Core/View/UIKit/RadioButtonToggleUIView.swift:RadioButtonToggleUIView
  - leboncoin/spark-ios#Modules/Components/Checkbox/Sources/Core/View/UIKit/CheckboxControlUIView.swift:CheckboxControlUIView
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/Container/ProgressBarContainerUIView.swift:ProgressBarContainerUIView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 300dcdf8d4c5
---

# StarUIView

[← all components](../../README.md) · 74.1 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title StarUIView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["StarUIView"]{0.184, 0.950, 0.714, 0.920, 1.000, 1.000, 1.000, 0.000, 1.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 18%, below threshold |
| API Design | 0.10 | 70% | 4 of 4 | 95% |
| Documentation | 0.10 | 70% | 5 of 6 | 71% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView      2 styles, 2 hardcoded
├─ UIColor
└─ UIColor
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 2 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title StarUIView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    StarUIView: [0.93, 0.50] radius: 8, color: #1a7f37
    Cell: [0.82, 0.38]
    SparkAdaptiveUIStackView: [0.73, 0.90]
    RadioButtonToggleUIView: [0.45, 0.12]
    CheckboxControlUIView: [0.37, 0.24]
    ProgressBarContainerUIView: [0.33, 0.69]
    SparkUISpinner: [0.29, 0.37]
    TabBackgroundLineDeprecated: [0.28, 0.40]
    CompanyAvatarPlaceholder: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Cell](../leboncoin-spark-android/spark-cell.md) |
| 0.24 | 1 | [SparkAdaptiveUIStackView](spark-sparkadaptiveuistackview.md) |
| 0.26 | 1 | [RadioButtonToggleUIView](spark-radiobuttontoggleuiview.md) |
| 0.26 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.26 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.26 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.26 | 1 | [TabBackgroundLineDeprecated](sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.28 | 1 | [CompanyAvatarPlaceholder](../leboncoin-spark-android/spark-companyavatarplaceholder.md) |
| 0.28 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.28 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.28 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.28 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.28 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.28 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.29 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.29 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.29 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.29 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.30 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.30 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.30 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.30 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.30 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.30 | 1 | [ProgressTrackerTrackUIView](spark-progresstrackertrackuiview.md) |
| 0.30 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.30 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.30 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.30 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.30 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.30 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.30 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.31 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.31 | 1 | [Col](../ant-design-ant-design/antd-col.md) |
| 0.31 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.31 | 1 | [SparkCard](../leboncoin-spark-android/spark-sparkcard.md) |
| 0.31 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.31 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Rating/Sources/Core/Deprecated/View/UIKit/StarUIView.swift`
- Read on 2026-12-02
- Fingerprint `300dcdf8d4c5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
