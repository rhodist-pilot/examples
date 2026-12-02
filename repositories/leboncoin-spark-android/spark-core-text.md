---
component: leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/components/text/Text.kt:Text
name: Text
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 52.18
dimensions:
  accessibility: null
  api-design: 0.719
  code-quality: 0.9931
  composition: 0.75
  dependencies: 1
  documentation: 0.3571
  i18n: 0
  performance: 0.3334
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.2222
  versioning: null
findings: 13
failing:
  - color-tokens
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - locale-aware-formatting
  - state-coverage
  - test-existence
  - typography-tokens
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/components/text/Text.kt:SparkText
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/meter/Meter.kt:Circular
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/rating/RatingLong.kt:RatingFull
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/badge/Badge.kt:Badge
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/chips/ChipOutlined.kt:ChipOutlined
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e9c91592d274
---

# Text

[← all components](../../README.md) · 52.2 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title Text
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Text"]{0.222, 0.719, 0.357, 0.000, 0.333, 0.993, 1.000, 0.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 22%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 72% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 99% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Locale-aware formatting | Internationalization | 0% | Dates, numbers and currency are formatted for the reader's locale. | Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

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
SparkText  12 styles
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [SparkText](spark-core-sparktext.md) | — | 54.0 |

## How it compares

```mermaid
quadrantChart
    title Text
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Text: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkText: [0.82, 0.52]
    Circular: [0.28, 0.82]
    RatingFull: [0.27, 0.90]
    Badge · spark: [0.23, 0.82]
    ChipOutlined +1 tied: [0.16, 0.87]
    Illustration: [0.13, 0.82]
    RatingSimple: [0.10, 0.87]
    NzQrcodeSvg: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [SparkText](spark-core-sparktext.md) |
| 0.31 | 1 | [Circular](spark-circular.md) |
| 0.31 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.31 | 1 | [Badge · spark](spark-badge.md) |
| 0.32 | 2 | [ChipOutlined](spark-chipoutlined.md), [ChipTinted](spark-chiptinted.md) |
| 0.32 | 1 | [Illustration](spark-illustration.md) |
| 0.33 | 1 | [RatingSimple](spark-ratingsimple.md) |
| 0.33 | 1 | [NzQrcodeSvg](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcodesvg.md) |
| 0.34 | 1 | [RatingSimpleLarge](spark-ratingsimplelarge.md) |
| 0.34 | 1 | [NzQrcodeCanvas](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) |
| 0.34 | 1 | [FileUploadButton](spark-fileuploadbutton.md) |
| 0.34 | 5 | [DismissibleDrawerSheet](spark-dismissibledrawersheet.md), [ModalDrawerSheet](spark-modaldrawersheet.md), [SparkDismissibleDrawerSheet](spark-sparkdismissibledrawersheet.md), [SparkModalDrawerSheet](spark-sparkmodaldrawersheet.md), [SparkPermanentDrawerSheet](spark-sparkpermanentdrawersheet.md) |
| 0.34 | 1 | [UserAvatar](spark-useravatar.md) |
| 0.35 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.35 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.35 | 1 | [ChipDashed](spark-chipdashed.md) |
| 0.35 | 1 | [TextLink](spark-textlink.md) |
| 0.36 | 1 | [Icon](spark-core-icon.md) |
| 0.36 | 1 | [SparkAdaptiveUIStackView](../leboncoin-spark-ios/spark-sparkadaptiveuistackview.md) |
| 0.36 | 1 | [StepperForm](spark-stepperform.md) |
| 0.36 | 1 | [Badge · naive-ui](../tusen-ai-naive-ui/naive-ui-badge.md) |
| 0.36 | 1 | [Stepper](spark-stepper.md) |
| 0.36 | 1 | [FileUploadSingleButton](spark-fileuploadsinglebutton.md) |
| 0.36 | 1 | [MiddleText](spark-middletext.md) |
| 0.36 | 1 | [Progressbar](spark-progressbar.md) |
| 0.36 | 1 | [ChipSelectable](spark-chipselectable.md) |
| 0.37 | 1 | [CascaderSelectMenu](../tusen-ai-naive-ui/naive-ui-cascaderselectmenu.md) |
| 0.37 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.37 | 1 | [NzSliderTrack](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidertrack.md) |
| 0.37 | 2 | [SegmentedGauge](spark-segmentedgauge.md), [SegmentedGaugeShort](spark-segmentedgaugeshort.md) |
| 0.37 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.37 | 1 | [DropdownMenu](spark-dropdownmenu.md) |
| 0.37 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.37 | 1 | [SparkUserAvatar](spark-sparkuseravatar.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-core/src/commonMain/kotlin/com/adevinta/spark/components/text/Text.kt`
- Read on 2026-12-02
- Fingerprint `e9c91592d274`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
