---
component: leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:PulseColorsExample
name: PulseColorsExample
repository: leboncoin/spark-android
origin: written
owner: "@soulcramer, @leboncoin/android"
ownerSource: codeowners
version: null
score: 50.73
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.8992
  composition: 0.375
  dependencies: 1
  documentation: 0.1
  i18n: 0
  performance: 0.3334
  resilience: null
  security: 1
  testing: 0
  token-compliance: 0.8182
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - small-files
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:PulseShapesExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:PulseTimingExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:ShakePresetsExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:BasicPulseExample
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt:CounterComponentsExample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e76b11c1b5d6
---

# PulseColorsExample

[← all components](../../README.md) · 50.7 · compose · leboncoin/spark-android

**Owners:** [@soulcramer](https://github.com/soulcramer), [@leboncoin/android](https://github.com/orgs/leboncoin/teams/android) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title PulseColorsExample
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["PulseColorsExample"]{0.818, 0.500, 0.100, 0.000, 0.333, 0.899, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 4 of 5 | 82% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 33%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 · 2 could not be checked | 90% |
| Dependencies | 0.07 | 70% | 1 of 1 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 19 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Spacing tokens | Design Token Compliance | 33% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| File size | Code Quality | 40% | The component is small enough to read in one sitting. | The component is 663 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |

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

3 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Column     2 styles
├─ Text    name "Pulse animations with different colors for diff…"  ·  1 styles
└─ Column  3 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Text** — Text written directly into the component, not through translation.
- (~) **Column** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 2 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [PulseShapesExample](spark-catalog-pulseshapesexample.md) | identical |
| [PulseTimingExample](spark-catalog-pulsetimingexample.md) | identical |

## How it compares

```mermaid
quadrantChart
    title PulseColorsExample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PulseColorsExample +2 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ShakePresetsExample: [0.82, 0.50]
    BasicPulseExample: [0.78, 0.52]
    CounterComponentsExample: [0.29, 0.50]
    ColorItemView: [0.23, 0.90]
    CounterFormattedExample: [0.20, 0.52]
    ShakeRetriggerExample: [0.18, 0.52]
    CounterBasicExample: [0.13, 0.52]
    ColorItem: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 2 | [PulseShapesExample](spark-catalog-pulseshapesexample.md), [PulseTimingExample](spark-catalog-pulsetimingexample.md) |
| 0.01 | 1 | [ShakePresetsExample](spark-catalog-shakepresetsexample.md) |
| 0.02 | 1 | [BasicPulseExample](spark-catalog-basicpulseexample.md) |
| 0.12 | 1 | [CounterComponentsExample](spark-catalog-countercomponentsexample.md) |
| 0.13 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.14 | 1 | [CounterFormattedExample](spark-catalog-counterformattedexample.md) |
| 0.14 | 1 | [ShakeRetriggerExample](spark-catalog-shakeretriggerexample.md) |
| 0.15 | 1 | [CounterBasicExample](spark-catalog-counterbasicexample.md) |
| 0.17 | 1 | [ColorItem](spark-core-coloritem.md) |
| 0.17 | 1 | [BenchmarkExampleItem](catalog-benchmarkexampleitem.md) |
| 0.18 | 2 | [CardContent · spark-catalog](spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.19 | 1 | [EnergyRatingExample](spark-catalog-energyratingexample.md) |
| 0.19 | 1 | [WipIllustration](spark-catalog-wipillustration.md) |
| 0.19 | 1 | [MultiRowExample](spark-catalog-multirowexample.md) |
| 0.19 | 1 | [FilterExample](spark-catalog-filterexample.md) |
| 0.20 | 2 | [LabeledCheckboxGroupHorizontalExample](spark-catalog-labeledcheckboxgrouphorizontalexample.md), [LabeledRadioButtonGroupHorizontalExample](spark-catalog-labeledradiobuttongrouphorizontalexample.md) |
| 0.20 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.20 | 1 | [SingleRowExample](spark-catalog-singlerowexample.md) |
| 0.21 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.21 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.21 | 1 | [RatingSimpleSample](spark-catalog-ratingsimplesample.md) |
| 0.21 | 1 | [PriceLevelExample](spark-catalog-pricelevelexample.md) |
| 0.21 | 1 | [ShakeErrorExample](spark-catalog-shakeerrorexample.md) |
| 0.21 | 1 | [PreviewFileTexts](spark-previewfiletexts.md) |
| 0.21 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.22 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.22 | 2 | [CustomColorsExample](spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](spark-catalog-threesegmenttypesexample.md) |
| 0.23 | 1 | [TextContent · spark-catalog](spark-catalog-examples-samples-bottomsheet-bottomsheetexamples-6d846a5f-textcontent.md) |
| 0.23 | 1 | [TextContent · spark-catalog](spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-textcontent.md) |
| 0.23 | 1 | [ContentTypesExample](spark-catalog-contenttypesexample.md) |
| 0.23 | 1 | [AvatarLetterState](spark-avatarletterstate.md) |
| 0.23 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.23 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.24 | 1 | [RatingInputSample](spark-catalog-ratinginputsample.md) |
| 0.24 | 1 | [LabeledCheckboxGroupExample](spark-catalog-labeledcheckboxgroupexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/animation/AnimationExamples.kt`
- Read on 2026-12-02
- Fingerprint `e76b11c1b5d6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
