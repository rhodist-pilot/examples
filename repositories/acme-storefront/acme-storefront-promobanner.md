---
component: acme/storefront#src/components/PromoBanner.vue:PromoBanner
name: PromoBanner
repository: acme/storefront
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.87
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 1
  resilience: 0
  security: 0.8261
  testing: 0.3077
  token-compliance: 0.08
  versioning: null
findings: 21
failing:
  - accessibility-tests
  - border-tokens
  - changelog
  - color-tokens
  - component-description
  - composed-content
  - edge-case-coverage
  - input-defaults
  - input-documentation
  - interaction-tests
  - no-raw-markup
  - null-tolerance
  - spacing-tokens
  - state-coverage
  - text-overflow-handling
  - theme-compatibility
  - translatable-text
  - typography-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/image/AvatarUser.kt:AvatarLetterState
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Layout/LayoutSpacingItemView.swift:LayoutSpacingItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Dims/DimItemView.swift:DimItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Typography/TypographyItemView.swift:TypographyItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Other/Theme/Border/BorderItemView.swift:BorderItemView
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 57e4b9398019
---

# PromoBanner

[← all components](../../README.md) · 57.9 · vue · acme/storefront

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PromoBanner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["PromoBanner"]{1.000, 0.080, 0.800, 0.143, 0.308, 1.000, 1.000, 1.000, 0.000, 0.000, 0.750, 0.826}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 6 | 8%, below threshold |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 83%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Raw markup | Security | 0% | The component never hands the renderer unsanitized text to interpret as markup. | Avoid handing the renderer a string to interpret as markup. Where it is unavoidable, pass the content through a trusted sanitization library first. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input documentation | Documentation | 50% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: dismissible. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div        when visible is true  ·  7 styles, 7 hardcoded
├─ p       text from computed  ·  2 styles, 2 hardcoded
└─ button  name "×"  ·  when dismissible is true  ·  4 styles, 4 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **div** — 7 hardcoded style values that could come from design tokens.
- (~) **p** — 2 hardcoded style values that could come from design tokens.
- (~) **button** — 4 hardcoded style values that could come from design tokens.
- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title PromoBanner
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PromoBanner: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarLetterState: [0.82, 0.90]
    LayoutSpacingItemView: [0.64, 0.67]
    DimItemView: [0.60, 0.67]
    TypographyItemView: [0.59, 0.67]
    BorderItemView: [0.55, 0.67]
    ProgressTrackerIndicatorView: [0.54, 0.53]
    WipIllustration: [0.40, 0.58]
    CardContent · spark-catalog +1 tied: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.26 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.26 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.26 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.26 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.26 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.27 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.28 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.28 | 1 | [EmptyExamplesState](../leboncoin-spark-android/spark-catalog-emptyexamplesstate.md) |
| 0.29 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.29 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.29 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.29 | 1 | [PriceTag](../acme-design-system/installed-pods-sources-storefront-pricetag.md) |
| 0.29 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.30 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.30 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.30 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.30 | 1 | [NzCronExpressionLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcronexpressionlabel.md) |
| 0.30 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.30 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.30 | 1 | [Item](../leboncoin-spark-android/spark-core-item.md) |
| 0.31 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.31 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.31 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.31 | 3 | [PulseColorsExample](../leboncoin-spark-android/spark-catalog-pulsecolorsexample.md), [PulseShapesExample](../leboncoin-spark-android/spark-catalog-pulseshapesexample.md), [PulseTimingExample](../leboncoin-spark-android/spark-catalog-pulsetimingexample.md) |
| 0.31 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.31 | 1 | [Home](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.31 | 1 | [BasicPulseExample](../leboncoin-spark-android/spark-catalog-basicpulseexample.md) |
| 0.31 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.31 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.31 | 1 | [CartBadge](acme-storefront-cartbadge.md) |
| 0.31 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.31 | 1 | [ShakeRetriggerExample](../leboncoin-spark-android/spark-catalog-shakeretriggerexample.md) |
| 0.32 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.32 | 1 | [Switch](../tailwindlabs-headlessui/playground-vue-switch.md) |
| 0.32 | 1 | [AspectRatio](../radix-ui-primitives/radix-ui-react-aspect-ratio-aspectratio.md) |
| 0.32 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/components/PromoBanner.vue`
- Read on 2026-12-02
- Fingerprint `57e4b9398019`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
