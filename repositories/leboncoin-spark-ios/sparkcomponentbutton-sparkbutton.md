---
component: leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/SwiftUI/SparkButton.swift:SparkButton
name: SparkButton
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.21
dimensions:
  accessibility: null
  api-design: 0.5087
  code-quality: 0.9722
  composition: 1
  dependencies: 1
  documentation: 0.875
  i18n: null
  performance: 1
  resilience: 0.3125
  security: 1
  testing: 0.4154
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - error-containment
  - few-inputs
  - input-naming
  - interaction-tests
  - loading-state-handling
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Chip/Sources/Core/View/Deprecated/ChipView.swift:ChipView
  - leboncoin/spark-ios#Modules/Components/TextLink/Sources/Core/View/Deprecated/TextLinkView.swift:TextLinkView
  - leboncoin/spark-ios#Modules/Components/Card/Sources/Core/View/SwiftUI/SparkCard.swift:SparkCard
  - leboncoin/spark-ios#Modules/Components/Divider/Sources/Core/View/SwiftUI/SparkDivider.swift:SparkDivider
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/SparkTag.swift:SparkTag
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 85e621a72d5f
---

# SparkButton

[← all components](../../README.md) · 79.2 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkButton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SparkButton"]{1.000, 0.509, 0.875, 0.415, 1.000, 0.972, 1.000, 0.313, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 7 | 51%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 88% |
| Testing | 0.12 | 60% | 2 of 5 | 42%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 97% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 31%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: action (event), content (slot), image (slot), label (slot). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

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
self  accessibilityIdentifier="(dynamic)"  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ChipView: [0.82, 0.38]
    TextLinkView: [0.78, 0.40]
    SparkCard: [0.66, 0.51]
    SparkDivider: [0.40, 0.56]
    SparkTag: [0.38, 0.10]
    AccessibleAnimationModifier: [0.35, 0.42]
    ConfigurationItemView +1 tied: [0.29, 0.68]
    RatingDisplayView: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [ChipView](sparkcomponentchip-chipview.md) |
| 0.38 | 1 | [TextLinkView](sparkcomponenttextlink-textlinkview.md) |
| 0.38 | 1 | [SparkCard](sparkcomponentcard-sparkcard.md) |
| 0.40 | 1 | [SparkDivider](sparkcomponentdivider-sparkdivider.md) |
| 0.40 | 1 | [SparkTag](sparkcomponenttag-sparktag.md) |
| 0.40 | 1 | [AccessibleAnimationModifier](sparkcommon-accessibleanimationmodifier.md) |
| 0.40 | 2 | [ConfigurationItemView](sparkdemo-configurationitemview.md), [ItemConfigurationView](sparkdemo-itemconfigurationview.md) |
| 0.41 | 1 | [RatingDisplayView](sparkcomponentrating-ratingdisplayview.md) |
| 0.41 | 1 | [TextFieldAddon](sparkcomponenttextinput-textfieldaddon.md) |
| 0.42 | 1 | [SparkAwarenessCard](sparkcomponentcard-sparkawarenesscard.md) |
| 0.42 | 1 | [SparkSegmentedGauge](sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.42 | 1 | [SparkChip](sparkcomponentchip-sparkchip.md) |
| 0.42 | 1 | [IconView](sparkcomponenticon-iconview.md) |
| 0.42 | 1 | [Snackbar](sparkcomponentsnackbar-snackbar.md) |
| 0.42 | 1 | [Avatar.Group](../ant-design-ant-design/antd-avatar-group.md) |
| 0.43 | 1 | [TextField](../leboncoin-spark-android/spark-textfield.md) |
| 0.43 | 1 | [NzSubmenuNoneInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.43 | 1 | [TabGroup](../leboncoin-spark-android/spark-tabgroup.md) |
| 0.43 | 1 | [RadioButtonView](sparkcomponentradiobutton-radiobuttonview.md) |
| 0.43 | 1 | [SparkAdaptiveStack](sparkcommon-sparkadaptivestack.md) |
| 0.43 | 1 | [DividerView](sparkcomponentdivider-dividerview.md) |
| 0.43 | 1 | [ReversibleHStack](sparkcommon-reversiblehstack.md) |
| 0.43 | 1 | [ModalNavigationDrawer](../leboncoin-spark-android/spark-modalnavigationdrawer.md) |
| 0.44 | 1 | [DismissibleNavigationDrawer](../leboncoin-spark-android/spark-dismissiblenavigationdrawer.md) |
| 0.44 | 1 | [WaFormatNumber](../shoelace-style-webawesome/awesome-me-webawesome-waformatnumber.md) |
| 0.44 | 1 | [WaRelativeTime](../shoelace-style-webawesome/awesome-me-webawesome-warelativetime.md) |
| 0.44 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.44 | 1 | [SparkAvatar](../leboncoin-spark-android/spark-sparkavatar.md) |
| 0.44 | 1 | [SparkTextField](sparkcomponenttextinput-sparktextfield.md) |
| 0.44 | 1 | [SparkTabGroup](../leboncoin-spark-android/spark-sparktabgroup.md) |
| 0.44 | 1 | [RatingSimple](../leboncoin-spark-android/spark-ratingsimple.md) |
| 0.44 | 1 | [NzSliderHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderhandle.md) |
| 0.44 | 1 | [SparkRatingDisplay](sparkcomponentrating-sparkratingdisplay.md) |
| 0.45 | 1 | [AnimatedNullableVisibility](../leboncoin-spark-android/spark-catalog-animatednullablevisibility.md) |
| 0.45 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.45 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.45 | 1 | [RatingSimpleLarge](../leboncoin-spark-android/spark-ratingsimplelarge.md) |
| 0.45 | 1 | [WaFormatDate](../shoelace-style-webawesome/awesome-me-webawesome-waformatdate.md) |
| 0.45 | 1 | [Segmented](../ant-design-ant-design/antd-segmented.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Button/Sources/Core/View/SwiftUI/SparkButton.swift`
- Read on 2026-12-02
- Fingerprint `85e621a72d5f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
