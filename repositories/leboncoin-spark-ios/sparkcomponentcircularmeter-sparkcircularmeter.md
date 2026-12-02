---
component: leboncoin/spark-ios#Modules/Components/CircularMeter/Sources/Core/View/SparkCircularMeter.swift:SparkCircularMeter
name: SparkCircularMeter
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 77.77
dimensions:
  accessibility: null
  api-design: 0.5833
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.7857
  i18n: null
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.54
  token-compliance: 0.8125
  versioning: 1
findings: 8
failing:
  - accessibility-tests
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-naming
  - spacing-tokens
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/Template/AwarenessCard/View/SparkAwarenessCard.swift:SparkAwarenessCard
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/SwiftUI/SparkRatingDisplay.swift:SparkRatingDisplay
  - leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/Deprecated/IconView.swift:IconView
  - huntabyte/bits-ui#docs/src/lib/components/demo-container.svelte:DemoContainer
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 3cfad3a0bee3
---

# SparkCircularMeter

[← all components](../../README.md) · 77.8 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkCircularMeter
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkCircularMeter"]{0.813, 0.583, 0.786, 0.540, 1.000, 1.000, 1.000, 0.500, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 3 of 4 | 81% |
| API Design | 0.10 | 70% | 2 of 5 | 58%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: contentLabel (slot), icon (slot), image (slot), valueLabel (slot). |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Spacing tokens | Design Token Compliance | 50% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 4 deep: 0 interactive, 5 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkHStack     accessibilityElement="combine"  ·  accessibilityIdentifier="(dynamic)"  ·  accessibilityValue="(dynamic)"  ·  2 styles
├─ ZStack
│  ├─ Circle
│  ├─ Circle    1 styles
│  └─ VStack    when isInsideContent is true  ·  1 styles
│     ├─ image  slot: image  ·  when image is provided  ·  accessibilityHidden="true"
│     ├─ icon   slot: icon  ·  when image is not provided and icon is provided  ·  accessibilityHidden="true"
│     ├─ self   when image is not provided and icon is not provided
│     └─ self   when image is not provided
└─ self
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.
- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkHStack](sparkcommon-sparkhstack.md) | — | 69.5 |

## How it compares

```mermaid
quadrantChart
    title SparkCircularMeter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkCircularMeter: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkAwarenessCard: [0.82, 0.19]
    Tag: [0.42, 0.19]
    SparkRatingDisplay: [0.26, 0.32]
    IconView: [0.19, 0.17]
    DemoContainer: [0.17, 0.12]
    ReversibleHStack: [0.11, 0.27]
    Stack: [0.08, 0.72]
    SparkTag: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) |
| 0.32 | 1 | [Tag](../acme-design-system/acmetag-tag.md) |
| 0.35 | 1 | [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md) |
| 0.37 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.37 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.38 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.39 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |
| 0.39 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.39 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) |
| 0.40 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.40 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.40 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |
| 0.40 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.40 | 1 | [TagView](sparkcomponenttag-tagview.md) |
| 0.40 | 1 | [SparkSpinner](sparkcomponentspinner-sparkspinner.md) |
| 0.40 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.41 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.41 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.41 | 1 | [ComponentPreview](../huntabyte-bits-ui/docs-componentpreview.md) |
| 0.41 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.41 | 1 | [FormFieldView](sparkcomponentformfield-formfieldview.md) |
| 0.41 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.42 | 1 | [PurePanel](../ant-design-ant-design/antd-components-notification-purepanel-purepanel.md) |
| 0.42 | 1 | [Carousel.Slide](../leboncoin-spark-web/spark-ui-components-carousel-slide.md) |
| 0.42 | 1 | [ToastProvider](../leboncoin-spark-web/spark-ui-components-toastprovider.md) |
| 0.42 | 1 | [ProgressTracker.StepIndicator](../leboncoin-spark-web/spark-ui-components-progresstracker-stepindicator.md) |
| 0.42 | 2 | [SparkOptionalHStack](sparkcommon-sparkoptionalhstack.md), [SparkOptionalVStack](sparkcommon-sparkoptionalvstack.md) |
| 0.42 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.42 | 1 | [Alert.ErrorBoundary](../ant-design-ant-design/antd-alert-errorboundary.md) |
| 0.42 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.42 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.42 | 1 | [BackLayerTransition](../leboncoin-spark-android/spark-catalog-backlayertransition.md) |
| 0.42 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.42 | 1 | [MenuSubDirectionTest](../sveltejs-kit/tests-menusubdirectiontest.md) |
| 0.42 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.42 | 2 | [SparkHStack](sparkcommon-sparkhstack.md), [SparkLazyHStack](sparkcommon-sparklazyhstack.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/CircularMeter/Sources/Core/View/SparkCircularMeter.swift`
- Read on 2026-12-02
- Fingerprint `3cfad3a0bee3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
