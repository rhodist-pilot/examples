---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt:Circular
name: Circular
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 83.44
dimensions:
  accessibility: null
  api-design: 0.96
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.625
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 7
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - locale-aware-formatting
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingLong.kt:RatingFull
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipOutlined.kt:ChipOutlined
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipTinted.kt:ChipTinted
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt:RatingSimpleLarge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingSmall.kt:RatingSimple
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ee1abd784203
---

# Circular

[← all components](../../README.md) · 83.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Circular
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Circular"]{1.000, 0.960, 0.625, 0.860, 0.333, 1.000, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 96% |
| Documentation | 0.10 | 70% | 4 of 7 | 63%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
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

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
SparkCircularMeter
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| SparkCircularMeter | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Circular
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Circular: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingFull: [0.82, 0.73]
    ChipOutlined +1 tied: [0.52, 0.65]
    RatingSimpleLarge: [0.47, 0.63]
    RatingSimple: [0.45, 0.64]
    Badge: [0.41, 0.51]
    Illustration: [0.29, 0.51]
    ChipDashed: [0.13, 0.65]
    Spacer: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.18 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.19 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.19 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.19 | 1 | [Badge](spark-badge.md) |
| 0.21 | 1 | [Illustration](spark-illustration.md) |
| 0.23 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.23 | 1 | [Spacer](spark-core-spacer.md) |
| 0.24 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.24 | 1 | [Spinner](spark-spinner.md) |
| 0.24 | 1 | [Content](spark-content.md) |
| 0.24 | 2 | [ProgressTrackerColumn](spark-progresstrackercolumn.md), [ProgressTrackerRow](spark-progresstrackerrow.md) |
| 0.24 | 1 | [AnimatedCounterText](spark-animatedcountertext.md) |
| 0.25 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.25 | 1 | [ModeWatcherFull](../svecosystem-mode-watcher/mode-watcher-modewatcherfull.md) |
| 0.25 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.25 | 1 | [IconDemoScreen](spark-catalog-icondemoscreen.md) |
| 0.25 | 1 | [PermanentDrawerSheet](spark-permanentdrawersheet.md) |
| 0.25 | 1 | [SparkUIIcon](../leboncoin-spark-ios/spark-sparkuiicon.md) |
| 0.25 | 1 | [Progressbar](spark-progressbar.md) |
| 0.25 | 1 | [SparkUIRatingInput](../leboncoin-spark-ios/spark-sparkuiratinginput.md) |
| 0.26 | 1 | [NavHostSpark](spark-catalog-navhostspark.md) |
| 0.26 | 2 | [Indicator · spark](spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.26 | 1 | [ThemePicker](spark-catalog-themepicker.md) |
| 0.26 | 1 | [ExampleItem](spark-catalog-exampleitem.md) |
| 0.26 | 1 | [ComponentConfiguratorItem](spark-catalog-componentconfiguratoritem.md) |
| 0.26 | 1 | [Icon](spark-core-icon.md) |
| 0.26 | 2 | [MainButton](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-mainbutton.md), [SupportButton](spark-catalog-configurator-samples-modal-modalconfigurator-1eca462f-supportbutton.md) |
| 0.26 | 1 | [TabsPanel](../mui-base-ui/base-ui-react-tabspanel.md) |
| 0.26 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.26 | 1 | [FontScaleItem](spark-catalog-fontscaleitem.md) |
| 0.26 | 1 | [Input.TextArea](../ant-design-ant-design/antd-input-textarea.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt`
- Read on 2026-12-02
- Fingerprint `ee1abd784203`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
