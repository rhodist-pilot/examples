---
component: acme/design-system#src/TextField/TextField.tsx:TextField
name: TextField
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 83.93
dimensions:
  accessibility: 0.78
  api-design: 0.7625
  code-quality: 1
  composition: 0.3
  dependencies: 1
  documentation: 1
  i18n: 0.6
  performance: 0.9995
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 0.7994
  versioning: null
findings: 13
failing:
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - element-access
  - form-field-name
  - form-integration
  - input-defaults
  - semantic-elements
  - spacing-tokens
  - style-overrides
  - text-overflow-handling
  - token-resolution-safety
  - visual-regression-baseline
similar:
  - acme/design-system#src/Switch/Switch.tsx:Switch
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/SparkBadge.swift:SparkBadge
  - acme/design-system#src/Checkbox/Checkbox.tsx:Checkbox
  - leboncoin/spark-ios#Modules/Components/Badge/Sources/Core/View/Deprecated/BadgeView.swift:BadgeView
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/Tag.swift:Tag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 2e97e19ed48d
---

# TextField

[← all components](../../README.md) · 83.9 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TextField"]{0.780, 0.799, 0.762, 1.000, 0.800, 1.000, 1.000, 1.000, 0.600, 1.000, 0.300, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 8 | 78%, below threshold |
| Design Token Compliance | 0.12 | 60% | 5 of 7 | 80% |
| API Design | 0.10 | 70% | 4 of 7 | 76% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 3 | 60% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 1 of 4 | 30%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 17 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Spacing tokens | Design Token Compliance | 33% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Semantic elements | Accessibility | 50% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Input defaults | API Design | 60% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 3 deep: 1 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div         text from computed  ·  3 styles, 1 hardcoded
├─ label    text from prop  ·  3 styles
│  └─ span  name "*"  ·  when required is true  ·  aria-hidden="true"
├─ input    aria-invalid="(dynamic)"  ·  aria-describedby="(dynamic)"  ·  6 styles
├─ p        text from prop  ·  when hint is true  ·  3 styles, 1 hardcoded
└─ p        text from prop  ·  when error is true  ·  role="alert"  ·  3 styles, 1 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 1 hardcoded style value that could come from design tokens.
- (i) **span** — Text written directly into the component, not through translation.
- (!) **input** — Interactive, with no accessible name.
- (~) **p** — 1 hardcoded style value that could come from design tokens.
- (~) **p** — 1 hardcoded style value that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
    Switch: [0.82, 0.10]
    SparkBadge: [0.66, 0.27]
    Checkbox: [0.64, 0.28]
    BadgeView: [0.30, 0.31]
    Tag: [0.13, 0.30]
    AcmeButton: [0.10, 0.39]
    TagView: [0.09, 0.27]
    FormFieldView: [0.08, 0.35]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.42 | 1 | [Switch](acme-react-switch.md) |
| 0.44 | 1 | [SparkBadge](../leboncoin-spark-ios/sparkcomponentbadge-sparkbadge.md) |
| 0.44 | 1 | [Checkbox](acme-react-checkbox.md) |
| 0.47 | 1 | [BadgeView](../leboncoin-spark-ios/sparkcomponentbadge-badgeview.md) |
| 0.49 | 1 | [Tag](acmetag-tag.md) |
| 0.49 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.49 | 1 | [TagView](../leboncoin-spark-ios/sparkcomponenttag-tagview.md) |
| 0.49 | 1 | [FormFieldView](../leboncoin-spark-ios/sparkcomponentformfield-formfieldview.md) |
| 0.50 | 1 | [SparkTag](../leboncoin-spark-ios/sparkcomponenttag-sparktag.md) |
| 0.50 | 1 | [CustomStepper](../leboncoin-spark-android/spark-catalog-customstepper.md) |
| 0.50 | 1 | [TabPanel](acme-react-tabpanel.md) |
| 0.50 | 1 | [Badge · AcmeKit](../acmekit/sources-badge.md) |
| 0.50 | 1 | [SparkIconToggleButton](../leboncoin-spark-android/spark-sparkicontogglebutton.md) |
| 0.50 | 1 | [Avatar](acme-react-avatar.md) |
| 0.50 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.50 | 1 | [Tabs](acme-react-tabs.md) |
| 0.50 | 1 | [SparkTextEditor](../leboncoin-spark-ios/sparkcomponenttextinput-sparktexteditor.md) |
| 0.51 | 1 | [SparkRatingSmall](../leboncoin-spark-android/spark-sparkratingsmall.md) |
| 0.51 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.51 | 1 | [StepperFormScaffold](../leboncoin-spark-android/spark-stepperformscaffold.md) |
| 0.51 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.51 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.51 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.51 | 1 | [TabList](acme-react-tablist.md) |
| 0.51 | 1 | [SparkRating](../leboncoin-spark-android/spark-sparkrating.md) |
| 0.51 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.51 | 1 | [ConfiguredIconToggleButton](../leboncoin-spark-android/spark-catalog-configuredicontogglebutton.md) |
| 0.51 | 1 | [SparkSegmentedGauge](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-sparksegmentedgauge.md) |
| 0.52 | 1 | [PlaceHolder](../leboncoin-spark-android/spark-placeholder.md) |
| 0.52 | 1 | [ShakeErrorExample](../leboncoin-spark-android/spark-catalog-shakeerrorexample.md) |
| 0.52 | 1 | [PriceTag](installed-pods-sources-storefront-pricetag.md) |
| 0.52 | 1 | [CheckboxStates](../leboncoin-spark-android/spark-checkboxstates.md) |
| 0.52 | 1 | [Field](fixture-feature-lit-base-class-field.md) |
| 0.52 | 1 | [SparkSpinner](../leboncoin-spark-ios/sparkcomponentspinner-sparkspinner.md) |
| 0.52 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.52 | 1 | [Badge · @acme/react](acme-react-badge.md) |
| 0.52 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.52 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.52 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/TextField/TextField.tsx`
- Read on 2026-12-02
- Fingerprint `2e97e19ed48d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
