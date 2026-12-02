---
component: acme/design-system#src/Checkbox/Checkbox.tsx:Checkbox
name: Checkbox
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 64.78
dimensions:
  accessibility: 0.5625
  api-design: 0.8125
  code-quality: 1
  composition: 0.3
  dependencies: 1
  documentation: 0.3571
  i18n: 0.6667
  performance: 1
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 0.7947
  versioning: null
findings: 16
failing:
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - form-field-name
  - form-integration
  - labels-from-page
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - text-overflow-handling
  - token-resolution-safety
  - usage-examples
  - usage-guidance
similar:
  - acme/design-system#src/Switch/Switch.tsx:Switch
  - ant-design/ant-design#components/color-picker/components/ColorHsbInput.tsx:ColorHsbInput
  - ant-design/ant-design#components/color-picker/components/ColorRgbInput.tsx:ColorRgbInput
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/card/CardConfigurator.kt:CardContent
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/card/CardHighlightedConfigurator.kt:CardContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 48b7f4fea254
---

# Checkbox

[← all components](../../README.md) · 64.8 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Checkbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Checkbox"]{0.563, 0.795, 0.813, 0.357, 0.000, 1.000, 1.000, 1.000, 0.667, 1.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 4 of 6 | 79% |
| API Design | 0.10 | 70% | 5 of 7 | 81% |
| Documentation | 0.10 | 70% | 2 of 6 | 36%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 67% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 4 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Spacing tokens | Design Token Compliance | 50% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div       3 styles, 2 hardcoded
├─ input  1 styles, 1 hardcoded
└─ label  text from prop  ·  2 styles
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 2 hardcoded style values that could come from design tokens.
- (!) **input** — Interactive, with no accessible name.
- (~) **input** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Checkbox
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Checkbox: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch: [0.82, 0.10]
    ColorHsbInput +1 tied: [0.19, 0.41]
    CardContent · spark-catalog +1 tied: [0.19, 0.37]
    BenchmarkExampleItem: [0.18, 0.15]
    ColorItemView: [0.17, 0.72]
    AvatarLetterState: [0.09, 0.77]
    DimItemView: [0.08, 0.51]
    LayoutSpacingItemView: [0.08, 0.51]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Switch](acme-react-switch.md) |
| 0.37 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.37 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.37 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.37 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.38 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.38 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.38 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.38 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.38 | 1 | [FilterSearch](../ant-design-ant-design/antd-filtersearch.md) |
| 0.38 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.38 | 3 | [PulseColorsExample](../leboncoin-spark-android/spark-catalog-pulsecolorsexample.md), [PulseShapesExample](../leboncoin-spark-android/spark-catalog-pulseshapesexample.md), [PulseTimingExample](../leboncoin-spark-android/spark-catalog-pulsetimingexample.md) |
| 0.38 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.38 | 1 | [BasicPulseExample](../leboncoin-spark-android/spark-catalog-basicpulseexample.md) |
| 0.38 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.39 | 1 | [Tabs](acme-react-tabs.md) |
| 0.39 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.39 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.39 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.39 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.39 | 2 | [LabeledCheckboxGroupHorizontalExample](../leboncoin-spark-android/spark-catalog-labeledcheckboxgrouphorizontalexample.md), [LabeledRadioButtonGroupHorizontalExample](../leboncoin-spark-android/spark-catalog-labeledradiobuttongrouphorizontalexample.md) |
| 0.39 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.39 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.40 | 1 | [DevModeView](../leboncoin-spark-ios/sparkdemo-devmodeview.md) |
| 0.40 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.40 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.40 | 1 | [ShakeRetriggerExample](../leboncoin-spark-android/spark-catalog-shakeretriggerexample.md) |
| 0.40 | 1 | [RatingSimpleSample](../leboncoin-spark-android/spark-catalog-ratingsimplesample.md) |
| 0.40 | 1 | [PriceLevelExample](../leboncoin-spark-android/spark-catalog-pricelevelexample.md) |
| 0.40 | 1 | [ShakeErrorExample](../leboncoin-spark-android/spark-catalog-shakeerrorexample.md) |
| 0.40 | 1 | [CounterComponentsExample](../leboncoin-spark-android/spark-catalog-countercomponentsexample.md) |
| 0.40 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.40 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.41 | 1 | [CircularSmall](../leboncoin-spark-android/spark-circularsmall.md) |
| 0.41 | 1 | [ConfiguredRating](../leboncoin-spark-android/spark-catalog-configuredrating.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/Checkbox/Checkbox.tsx`
- Read on 2026-12-02
- Fingerprint `48b7f4fea254`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
