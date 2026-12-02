---
component: leboncoin/spark-ios#Modules/Common/Sources/Core/View/Stack/UIKit/AdaptiveUIStackView.swift:SparkAdaptiveUIStackView
name: SparkAdaptiveUIStackView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 84.27
dimensions:
  accessibility: null
  api-design: 0.9178
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: 0
  performance: 1
  resilience: 0.8889
  security: 1
  testing: 0.58
  token-compliance: 1
  versioning: 1
findings: 5
failing:
  - accessibility-tests
  - edge-case-coverage
  - style-overrides
  - text-overflow-handling
  - usage-examples
similar:
  - tusen-ai/naive-ui#src/affix/src/Affix.tsx:Affix
  - NG-ZORRO/ng-zorro-antd#components/slider/track.component.ts:NzSliderTrack
  - tusen-ai/naive-ui#src/message/src/MessageProvider.tsx:MessageProvider
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabGroupDefaults.kt:Indicator
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/tab/TabRowDefaults.kt:Indicator
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: cb537cf68a75
---

# SparkAdaptiveUIStackView

[← all components](../../README.md) · 84.3 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkAdaptiveUIStackView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkAdaptiveUIStackView"]{1.000, 0.918, 0.786, 0.580, 1.000, 1.000, 1.000, 0.000, 0.889, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 92% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 58%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 89% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIStackView
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkAdaptiveUIStackView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkAdaptiveUIStackView: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.82, 0.10]
    NzSliderTrack: [0.62, 0.34]
    MessageProvider: [0.49, 0.10]
    Indicator · spark +1 tied: [0.37, 0.40]
    Timeline: [0.32, 0.18]
    SparkUIBadge: [0.31, 0.55]
    StarUIView: [0.16, 0.29]
    GridItem: [0.08, 0.17]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.21 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.22 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.23 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.23 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.23 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.24 | 1 | [StarUIView](spark-staruiview.md) |
| 0.25 | 1 | [GridItem](../tusen-ai-naive-ui/naive-ui-griditem.md) |
| 0.25 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.25 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.25 | 1 | [Watermark](../tusen-ai-naive-ui/naive-ui-watermark.md) |
| 0.25 | 1 | [Badge · spark](../leboncoin-spark-android/spark-badge.md) |
| 0.25 | 5 | [DismissibleDrawerSheet](../leboncoin-spark-android/spark-dismissibledrawersheet.md), [ModalDrawerSheet](../leboncoin-spark-android/spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](../leboncoin-spark-android/spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](../leboncoin-spark-android/spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](../leboncoin-spark-android/spark-sparkpermanentdrawersheet.md) |
| 0.26 | 1 | [Col · antd](../ant-design-ant-design/antd-col.md) |
| 0.27 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.27 | 1 | [SlotArea](../leboncoin-spark-android/spark-core-slotarea.md) |
| 0.27 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |
| 0.27 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.27 | 1 | [Grid](../tusen-ai-naive-ui/naive-ui-grid.md) |
| 0.27 | 1 | [Col · naive-ui](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.27 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.27 | 1 | [Illustration](../leboncoin-spark-android/spark-illustration.md) |
| 0.27 | 2 | [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md), [ErrorBoundaryHandler · next](../vercel-next-js/next-errorboundaryhandler.md) |
| 0.27 | 1 | [Spin](../tusen-ai-naive-ui/naive-ui-spin.md) |
| 0.27 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.27 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.28 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.28 | 1 | [FormFieldDynamicUIView](spark-formfielddynamicuiview.md) |
| 0.28 | 1 | [ColorItemShape](sparkdemo-coloritemshape.md) |
| 0.28 | 1 | [Transform](../react-component-color-picker/rc-component-color-picker-transform.md) |
| 0.28 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.28 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.28 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.28 | 1 | [Badge · naive-ui](../tusen-ai-naive-ui/naive-ui-badge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Common/Sources/Core/View/Stack/UIKit/AdaptiveUIStackView.swift`
- Read on 2026-12-02
- Fingerprint `cb537cf68a75`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
