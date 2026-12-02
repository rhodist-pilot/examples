---
component: leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldText
name: TextFieldText
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 85.88
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9511
  composition: 0.75
  dependencies: 1
  documentation: 0.5
  i18n: 1
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0.86
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - component-description
  - composed-content
  - few-runtime-dependencies
  - input-documentation
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/themes/ThemePicker.kt:HelperText
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/themes/ThemePicker.kt:SectionHeader
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/divider/DivivderConfigurator.kt:TextComposable
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:TextComposable
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt:TextFieldIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d0b6f56362a5
---

# TextFieldText

[← all components](../../README.md) · 85.9 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title TextFieldText
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["TextFieldText"]{1.000, 1.000, 0.500, 0.860, 0.333, 0.951, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 5 of 5 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 86% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, modifier. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |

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
Text  text from prop  ·  3 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Text** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TextFieldWithPrefixSuffixButton](spark-catalog-textfieldwithprefixsuffixbutton.md) | 57.4 |

## How it compares

```mermaid
quadrantChart
    title TextFieldText
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextFieldText: [0.93, 0.50] radius: 8, color: #1a7f37
    HelperText: [0.82, 0.17]
    SectionHeader: [0.32, 0.22]
    TextComposable · spark-catalog: [0.28, 0.28]
    TextComposable · spark: [0.26, 0.39]
    TextFieldIcon: [0.25, 0.40]
    CardTexts · spark-catalog +2 tied: [0.20, 0.25]
    StatisticNumber: [0.20, 0.37]
    Avatar: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [HelperText](spark-catalog-helpertext.md) |
| 0.26 | 1 | [SectionHeader](spark-catalog-sectionheader.md) |
| 0.27 | 1 | [TextComposable · spark-catalog](spark-catalog-textcomposable.md) |
| 0.27 | 1 | [TextComposable · spark](spark-textcomposable.md) |
| 0.28 | 1 | [TextFieldIcon](spark-textfieldicon.md) |
| 0.28 | 3 | [CardTexts · spark-catalog](spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md), [CardTexts · spark-catalog](spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md), [CardTexts · spark-catalog](spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) |
| 0.28 | 1 | [StatisticNumber](../ant-design-ant-design/antd-statisticnumber.md) |
| 0.30 | 1 | [Avatar](../acme-design-system/acme-react-avatar.md) |
| 0.30 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.30 | 1 | [SparkCircularProgressIndicator](spark-sparkcircularprogressindicator.md) |
| 0.31 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.31 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.31 | 1 | [SingleNumber](../ant-design-ant-design/antd-singlenumber.md) |
| 0.31 | 1 | [SparkLinearProgressIndicator](spark-sparklinearprogressindicator.md) |
| 0.31 | 1 | [LinearProgressIndicatorIndeterminate](spark-linearprogressindicatorindeterminate.md) |
| 0.31 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.31 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.31 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.31 | 1 | [PriceTag](../acme-storefront/acme-storefront-pricetag.md) |
| 0.31 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.31 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.31 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.32 | 1 | [LinearProgressIndicator](spark-linearprogressindicator.md) |
| 0.32 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.32 | 1 | [ProgressbarIndeterminate](spark-progressbarindeterminate.md) |
| 0.32 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.32 | 1 | [Spinner](spark-spinner.md) |
| 0.32 | 1 | [CircularProgressIndicator](spark-circularprogressindicator.md) |
| 0.32 | 2 | [SliderRange](../radix-ui-primitives/radix-ui-react-slider-sliderrange.md), [SliderTrack](../radix-ui-primitives/radix-ui-react-slider-slidertrack.md) |
| 0.32 | 1 | [SparkRating](spark-sparkrating.md) |
| 0.32 | 1 | [P](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.32 | 1 | [RatingFull](spark-ratingfull.md) |
| 0.32 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.32 | 1 | [AccessibleCounterText](spark-catalog-accessiblecountertext.md) |
| 0.33 | 1 | [SparkSpinner](spark-sparkspinner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark/src/main/kotlin/com/adevinta/spark/components/textfields/AddonScope.kt`
- Read on 2026-12-02
- Fingerprint `d0b6f56362a5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
