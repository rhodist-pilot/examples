---
component: leboncoin/spark-ios#.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift:SparkUIXXX
name: SparkUIXXX
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 76.33
dimensions:
  accessibility: null
  api-design: 0.9
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0.7857
  i18n: 1
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0.92
  token-compliance: 0.1673
  versioning: 1
findings: 6
failing:
  - color-tokens
  - few-todos
  - input-defaults
  - spacing-tokens
  - theme-compatibility
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Rating/Sources/Core/Display/View/UIKit/SparkUIRatingDisplay.swift:SparkUIRatingDisplay
  - leboncoin/spark-ios#Modules/Components/SegmentedGauge/Sources/Core/View/UIKit/SparkUISegmentedGauge.swift:SparkUISegmentedGauge
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/UIKit/SparkUITag.swift:SparkUITag
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkUIBadge.swift:SparkUIBadge
  - leboncoin/spark-ios#Modules/Components/ProgressBar/Sources/Core/Single/View/UIKit/Container/ProgressBarContainerUIView.swift:ProgressBarContainerUIView
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: 7938cf94c357
---

# SparkUIXXX

[← all components](../../README.md) · 76.3 · uikit · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkUIXXX
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SparkUIXXX"]{0.167, 0.900, 0.786, 0.920, 1.000, 0.917, 1.000, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 17%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Deferred work | Code Quality | 0% | The component's source records little deferred work in comments. | Resolve or file issues for the 10 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
UIView          accessibilityElement="true"  ·  identifier="(dynamic)"  ·  value="(dynamic)"  ·  1 styles, 1 hardcoded
├─ UIStackView  1 styles, 1 hardcoded
├─ UILabel
├─ UILabel
└─ UILabel
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **UIView** — 1 hardcoded style value that could come from design tokens.
- (~) **UIStackView** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) | identical |

## How it compares

```mermaid
quadrantChart
    title SparkUIXXX
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkUIXXX +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkUISegmentedGauge: [0.82, 0.55]
    SparkUITag: [0.58, 0.31]
    SparkUIBadge: [0.50, 0.71]
    ProgressBarContainerUIView: [0.47, 0.55]
    SparkUISpinner: [0.43, 0.39]
    SparkUISnackbar: [0.33, 0.55]
    DragHandle: [0.08, 0.37]
    SnackbarUIView: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [SparkUIRatingDisplay](spark-sparkuiratingdisplay.md) |
| 0.16 | 1 | [SparkUISegmentedGauge](spark-sparkuisegmentedgauge.md) |
| 0.19 | 1 | [SparkUITag](spark-sparkuitag.md) |
| 0.21 | 1 | [SparkUIBadge](spark-sparkuibadge.md) |
| 0.21 | 1 | [ProgressBarContainerUIView](spark-progressbarcontaineruiview.md) |
| 0.22 | 1 | [SparkUISpinner](spark-sparkuispinner.md) |
| 0.23 | 1 | [SparkUISnackbar](spark-sparkuisnackbar.md) |
| 0.27 | 1 | [DragHandle](../leboncoin-spark-android/spark-draghandle.md) |
| 0.27 | 1 | [SnackbarUIView](spark-snackbaruiview.md) |
| 0.27 | 1 | [IconUIView](spark-iconuiview.md) |
| 0.27 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.27 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.27 | 1 | [ButtonUIView](spark-buttonuiview.md) |
| 0.28 | 1 | [ProgressBarMainUIViewDeprecated](spark-progressbarmainuiviewdeprecated.md) |
| 0.28 | 1 | [SparkUIDivider](spark-sparkuidivider.md) |
| 0.28 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.28 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.28 | 1 | [SparkNavigationBar](../leboncoin-spark-android/spark-sparknavigationbar.md) |
| 0.29 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.29 | 1 | [SparkBadge](../leboncoin-spark-android/spark-sparkbadge.md) |
| 0.29 | 1 | [SpinnerUIView](spark-spinneruiview.md) |
| 0.29 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.29 | 1 | [ConfigedSegmentedControl](../leboncoin-spark-android/spark-catalog-configedsegmentedcontrol.md) |
| 0.29 | 1 | [SwitchUIView](spark-switchuiview.md) |
| 0.29 | 1 | [ContentView](spark-contentview.md) |
| 0.30 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.30 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.30 | 1 | [CheckboxCardStates](../leboncoin-spark-android/spark-checkboxcardstates.md) |
| 0.30 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.30 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.30 | 1 | [StarUIView](spark-staruiview.md) |
| 0.30 | 1 | [CatalogTabBar](../leboncoin-spark-android/spark-catalog-catalogtabbar.md) |
| 0.30 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.30 | 1 | [BadgeUIView](spark-badgeuiview.md) |
| 0.30 | 1 | [CheckboxControlUIView](spark-checkboxcontroluiview.md) |
| 0.30 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.30 | 1 | [FormFieldUIView](spark-formfielduiview.md) |
| 0.30 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.30 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `.claude/skills/spark-component-view/template/UIKit/SparkUIXXX.swift`
- Read on 2026-12-02
- Fingerprint `7938cf94c357`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
