---
component: acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
name: Tag
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: null
score: 66.36
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.75
  i18n: 0.7778
  performance: 1
  resilience: 1
  security: 1
  testing: 0.4
  token-compliance: 0.1745
  versioning: null
findings: 13
failing:
  - accessibility-tests
  - changelog
  - color-tokens
  - edge-case-coverage
  - element-access
  - input-naming
  - spacing-tokens
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/SparkSpinner.swift:SparkSpinner
  - leboncoin/spark-ios#Modules/Components/Tag/Sources/Core/View/SwiftUI/Deprecated/TagView.swift:TagView
  - leboncoin/spark-ios#Modules/Components/Spinner/Sources/Core/View/Deprecated/SpinnerView.swift:SpinnerView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/DevMode/DevModeView.swift:DevModeView
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/segmentedcontrol/SegmentedControlExamples.kt:EnergyRatingExample
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6a5e7228250c
---

# Tag

[← all components](../../README.md) · 66.4 · swiftui · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Tag"]{0.174, 0.667, 0.750, 0.400, 1.000, 1.000, 1.000, 0.778, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 4 | 17%, below threshold |
| API Design | 0.10 | 70% | 3 of 5 | 67%, below threshold |
| Documentation | 0.10 | 70% | 4 of 7 | 75% |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 78% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot). |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
HStack   5 styles, 1 hardcoded
├─ icon  slot: icon  ·  when icon is provided  ·  accessibilityHidden="true"
└─ Text  text from prop
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **HStack** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Tag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tag: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkSpinner: [0.82, 0.58]
    TagView: [0.66, 0.47]
    SpinnerView: [0.26, 0.53]
    DevModeView: [0.18, 0.49]
    EnergyRatingExample: [0.16, 0.10]
    DemoContainer: [0.14, 0.46]
    SparkTabItemRenderer: [0.11, 0.63]
    MultiRowExample: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [SparkSpinner](../leboncoin-spark-ios/sparkcomponentspinner-sparkspinner.md) |
| 0.27 | 1 | [TagView](../leboncoin-spark-ios/sparkcomponenttag-tagview.md) |
| 0.28 | 1 | [SpinnerView](../leboncoin-spark-ios/sparkcomponentspinner-spinnerview.md) |
| 0.28 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.28 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.28 | 1 | [DemoContainer](../huntabyte-bits-ui/docs-democontainer.md) |
| 0.28 | 1 | [SparkTabItemRenderer](../leboncoin-spark-ios/sparkcomponenttab-sparktabitemrenderer.md) |
| 0.28 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.28 | 1 | [BadgeView](../leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) |
| 0.28 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.28 | 1 | [Badge](acme-react-badge.md) |
| 0.28 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.29 | 1 | [ScenarioShowcase](../leboncoin-spark-android/catalog-scenarioshowcase.md) |
| 0.29 | 1 | [ScrollingList.Controls](../leboncoin-spark-web/spark-ui-components-scrollinglist-controls.md) |
| 0.29 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.29 | 1 | [SparkBadge](../leboncoin-spark-ios/sparkcomponentbadge-sparkbadge.md) |
| 0.29 | 1 | [Stack](../acme-ui-components/fixture-scoring-layout-primitive-stack.md) |
| 0.29 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.29 | 1 | [IconView](../leboncoin-spark-ios/sparkcomponenticon-iconview.md) |
| 0.30 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.30 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.30 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.30 | 2 | [HorizontalDivider](../leboncoin-spark-android/spark-horizontaldivider.md), [VerticalDivider](../leboncoin-spark-android/spark-verticaldivider.md) |
| 0.30 | 1 | [SupportingText](../leboncoin-spark-android/spark-supportingtext.md) |
| 0.30 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.30 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.31 | 1 | [ButtonGroupLayout](../leboncoin-spark-android/spark-catalog-buttongrouplayout.md) |
| 0.31 | 2 | [CustomColorsExample](../leboncoin-spark-android/spark-catalog-customcolorsexample.md), [ThreeSegmentTypesExample](../leboncoin-spark-android/spark-catalog-threesegmenttypesexample.md) |
| 0.31 | 1 | [InputOTPSlot](../leboncoin-spark-ios/sparkcomponentinputotp-inputotpslot.md) |
| 0.31 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) |
| 0.31 | 2 | [LabeledCheckboxGroupExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgroupexample.md), [LabeledRadioButtonGroupExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongroupexample.md) |
| 0.31 | 2 | [SwitchOff](../huntabyte-bits-ui/docs-switchoff.md), [SwitchOn](../huntabyte-bits-ui/docs-switchon.md) |
| 0.31 | 1 | [FileUploadPreviewGroupComponentView](../leboncoin-spark-ios/sparkdemo-fileuploadpreviewgroupcomponentview.md) |
| 0.31 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.31 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-swiftui-module/Sources/AcmeTag/Tag.swift`
- Read on 2026-12-02
- Fingerprint `6a5e7228250c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
