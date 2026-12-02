---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/filter/FiltersExamples.kt:InterFilter
name: InterFilter
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 51.38
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.8
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/filter/FiltersExamples.kt:UnionFilter
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/filter/FiltersExamples.kt:SingleFilter
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/CheckboxExamples.kt:CardTexts
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/RadioButtonExamples.kt:CardTexts
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/toggles/SwitchExamples.kt:CardTexts
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 55debdb03c8d
---

# InterFilter

[← all components](../../README.md) · 51.4 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title InterFilter
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["InterFilter"]{0.800, 0.500, 0.100, 0.000, 0.333, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 5 of 6 | 80% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 33%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 3 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Text     name "Intersection"  ·  2 styles
Text     name "The results shown on a union filter are all the…"  ·  1 styles
FlowRow  1 styles
FlowRow  1 styles
Text     name "• When there is no element selected (no filter…"  ·  1 styles
Text     text from computed  ·  1 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.
- (i) **Text** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [UnionFilter](spark-catalog-unionfilter.md) | identical |

## How it compares

```mermaid
quadrantChart
    title InterFilter
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    InterFilter +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    SingleFilter: [0.82, 0.50]
    CardTexts · spark-catalog +2 tied: [0.19, 0.72]
    TextComposable · spark: [0.12, 0.90]
    TextComposable · spark-catalog: [0.10, 0.76]
    CounterBasicExample: [0.10, 0.50]
    ToastView: [0.10, 0.72]
    CounterComponentsExample: [0.08, 0.49]
    ShakeRetriggerExample: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [UnionFilter](spark-catalog-unionfilter.md) |
| 0.10 | 1 | [SingleFilter](spark-catalog-singlefilter.md) |
| 0.28 | 3 | [CardTexts · spark-catalog](spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md), [CardTexts · spark-catalog](spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md), [CardTexts · spark-catalog](spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) |
| 0.29 | 1 | [TextComposable · spark](spark-textcomposable.md) |
| 0.30 | 1 | [TextComposable · spark-catalog](spark-catalog-textcomposable.md) |
| 0.30 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.30 | 1 | [ToastView](../leboncoin-spark-ios/sparkdemo-toastview.md) |
| 0.30 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.30 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.31 | 1 | [PlaceholderScenario](spark-catalog-placeholderscenario.md) |
| 0.31 | 1 | [SingleRowExample](spark-catalog-singlerowexample.md) |
| 0.31 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.31 | 1 | [SectionHeader](spark-catalog-sectionheader.md) |
| 0.31 | 1 | [MultiRowExample](spark-catalog-multirowexample.md) |
| 0.31 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.31 | 1 | [FilterExample](spark-catalog-filterexample.md) |
| 0.32 | 1 | [PriceLevelExample](spark-catalog-pricelevelexample.md) |
| 0.32 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.32 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.32 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.32 | 1 | [EnergyRatingExample](spark-catalog-energyratingexample.md) |
| 0.32 | 2 | [CustomColorsExample](spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](spark-catalog-threesegmenttypesexample.md) |
| 0.32 | 1 | [ContentTypesExample](spark-catalog-contenttypesexample.md) |
| 0.32 | 1 | [LabeledRadioButtonVerticalGroupExample](spark-catalog-labeledradiobuttonverticalgroupexample.md) |
| 0.32 | 1 | [PriceTag](../acme-storefront/acme-storefront-pricetag.md) |
| 0.32 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.32 | 2 | [LabeledCheckboxGroupHorizontalExample](spark-catalog-labeledcheckboxgrouphorizontalexample.md), [LabeledRadioButtonGroupHorizontalExample](spark-catalog-labeledradiobuttongrouphorizontalexample.md) |
| 0.32 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.33 | 3 | [PulseColorsExample](spark-catalog-pulsecolorsexample.md), [PulseShapesExample](spark-catalog-pulseshapesexample.md), [PulseTimingExample](spark-catalog-pulsetimingexample.md) |
| 0.33 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.33 | 1 | [HelperText](spark-catalog-helpertext.md) |
| 0.33 | 1 | [RatingSimpleSample](spark-catalog-ratingsimplesample.md) |
| 0.33 | 1 | [SizesExample](spark-catalog-sizesexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/chips/filter/FiltersExamples.kt`
- Read on 2026-12-02
- Fingerprint `55debdb03c8d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
