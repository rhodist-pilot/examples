---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/circular/SparkCircularMeter.kt:SparkCircularMeter
name: SparkCircularMeter
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 67.32
dimensions:
  accessibility: 1
  api-design: 0.9
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 0.3333
  versioning: null
findings: 11
failing:
  - color-tokens
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - locale-aware-formatting
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/progress/Spinner.kt:SparkSpinner
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt:CircularSmall
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt:Circular
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/gauge/SegmentedGauge.kt:Cell
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/animation/AnimatedCounterText.kt:AnimatedCounterText
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 78f8c72dae58
---

# SparkCircularMeter

[← all components](../../README.md) · 67.3 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title SparkCircularMeter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SparkCircularMeter"]{1.000, 0.333, 0.900, 0.071, 0.860, 0.333, 1.000, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 of 1 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 2 | 33%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 2 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, range, intent, size, content, modifier, suffix. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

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

5 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
CompositionLocalProvider
└─ Box                           progressBarRangeInfo="(dynamic)"  ·  2 styles, 1 hardcoded
   ├─ CircularProgressIndicator  clearAndSetSemantics="true"  ·  2 styles
   └─ Box                        clearAndSetSemantics="true"
      └─ Content
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Box** — 1 hardcoded style value that could come from design tokens.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CompositionLocalProvider | — | _not audited_ |
| Content | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SparkCircularMeter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkCircularMeter: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSpinner: [0.82, 0.66]
    CircularSmall: [0.68, 0.89]
    Circular: [0.55, 0.89]
    Cell: [0.50, 0.59]
    AnimatedCounterText: [0.46, 0.89]
    TextFieldIcon: [0.18, 0.75]
    ProgressBarContainerUIView: [0.11, 0.78]
    SparkCircularProgressIndicator: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [SparkSpinner](spark-sparkspinner.md) |
| 0.31 | 1 | [CircularSmall](spark-circularsmall.md) |
| 0.32 | 1 | [Circular](spark-circular.md) |
| 0.32 | 1 | [Cell](spark-cell.md) |
| 0.33 | 1 | [AnimatedCounterText](spark-animatedcountertext.md) |
| 0.34 | 1 | [TextFieldIcon](spark-textfieldicon.md) |
| 0.35 | 1 | [ProgressBarContainerUIView](../leboncoin-spark-ios/spark-progressbarcontaineruiview.md) |
| 0.35 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.35 | 1 | [Progress](../ant-design-ant-design/antd-components-image-progress-progress.md) |
| 0.35 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.35 | 1 | [SparkUISpinner](../leboncoin-spark-ios/spark-sparkuispinner.md) |
| 0.36 | 1 | [Steps](../ant-design-ant-design/antd-components-progress-steps-steps.md) |
| 0.36 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.36 | 1 | [RatingDisplay](spark-ratingdisplay.md) |
| 0.36 | 1 | [Spinner](spark-spinner.md) |
| 0.37 | 1 | [SparkProgressbar](spark-sparkprogressbar.md) |
| 0.37 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.37 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.37 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.37 | 1 | [Progressbar](spark-progressbar.md) |
| 0.37 | 1 | [RatingDisplayStar](../leboncoin-spark-web/spark-ui-components-ratingdisplaystar.md) |
| 0.37 | 2 | [SparkUIRatingDisplay](../leboncoin-spark-ios/spark-sparkuiratingdisplay.md), [SparkUIXXX](../leboncoin-spark-ios/spark-claude-skills-spark-component-view-template-uikit-sparkuixxx-sparkuixxx.md) |
| 0.37 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.37 | 1 | [SparkUIRatingInput](../leboncoin-spark-ios/spark-sparkuiratinginput.md) |
| 0.37 | 1 | [WaProgressBar](../shoelace-style-webawesome/awesome-me-webawesome-waprogressbar.md) |
| 0.37 | 1 | [Icon](spark-core-icon.md) |
| 0.37 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.38 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.38 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.38 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.38 | 1 | [ProgressIcon](../ant-design-ant-design/antd-progressicon.md) |
| 0.38 | 1 | [Line](../ant-design-ant-design/antd-line.md) |
| 0.38 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.38 | 1 | [TabUIView](../leboncoin-spark-ios/spark-tabuiview.md) |
| 0.38 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.38 | 1 | [ConfiguredRating](spark-catalog-configuredrating.md) |
| 0.38 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/meter/circular/SparkCircularMeter.kt`
- Read on 2026-12-02
- Fingerprint `78f8c72dae58`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
