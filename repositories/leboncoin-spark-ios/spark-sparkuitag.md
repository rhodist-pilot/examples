---
component: leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
name: SparkUITag
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 66.92
dimensions:
  accessibility: 0
  api-design: 0.9333
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.6667
  security: 1
  testing: 0.5
  token-compliance: 0.2743
  versioning: 1
findings: 7
failing:
  - accessibility-tests
  - edge-case-coverage
  - image-name
  - input-defaults
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
  - leboncoin/spark-ios#Modules/Components/Snackbar/Sources/Core/View/UIKit/SparkUISnackbar.swift:SparkUISnackbar
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/UIKit/SparkUIRatingDisplay.swift:SparkUIRatingDisplay
  - leboncoin/spark-ios#.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift:SparkUIXXX
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: a67b939b8734
---

# SparkUITag

[← all components](../../README.md) · 66.9 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUITag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["SparkUITag"]{0.000, 0.274, 0.933, 0.786, 0.500, 1.000, 1.000, 1.000, 1.000, 0.667, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 0 of 1 · 1 could not be checked | 0%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 3 | 27%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 93% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 67% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          accessibilityElement="true"
├─ UIStackView  1 styles, 1 hardcoded
├─ UIImageView
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkUITag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUITag: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUISegmentedGauge: [0.82, 0.74]
    SparkUISnackbar: [0.62, 0.74]
    SparkUIBadge: [0.41, 0.90]
    SparkUIRatingDisplay +1 tied: [0.35, 0.70]
    SparkUIDivider: [0.15, 0.79]
    NzCronExpressionLabel: [0.14, 0.73]
    ButtonGroupLayout: [0.11, 0.29]
    DevModeView: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.10 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.14 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.18 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.19 | 2 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md), [SparkUIXXX](spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.23 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.23 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.24 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.24 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.25 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.25 | 1 | [ContentView](spark-contentview.md) |
| 0.25 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.26 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.26 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.26 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.26 | 1 | [CheckboxCardStates](../leboncoin-spark-android/spark-checkboxcardstates.md) |
| 0.26 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.26 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.26 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.26 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.26 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.26 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.26 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.26 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.27 | 1 | [RatingStarUIView](spark-ratingstaruiview.md) |
| 0.27 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.27 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.27 | 1 | [ButtonUIImageView](spark-buttonuiimageview.md) |
| 0.27 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.27 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.28 | 1 | [SparkUIChip](spark-sparkuichip.md) |
| 0.28 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.28 | 1 | [Indicator · spark](../leboncoin-spark-android/spark-segmentedcontrol-segmentedcontroldefaults-ded196ab-indicator.md) |
| 0.28 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.28 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.28 | 1 | [InputOTPSlot](sparkcomponentinputotp-inputotpslot.md) |
| 0.28 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.28 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift`
- Read on 2026-12-02
- Fingerprint `a67b939b8734`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
