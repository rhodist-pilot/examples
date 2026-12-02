---
component: acme/ios#Sources/AcmeUI/QuantityStepper.swift:QuantityStepper
name: QuantityStepper
repository: acme/ios
origin: written
owner: null
ownerSource: null
version: null
score: 60.31
dimensions:
  accessibility: 0.5294
  api-design: 0.7857
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.5625
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.3077
  token-compliance: 0.105
  versioning: null
findings: 20
failing:
  - accessibility-tests
  - border-tokens
  - button-name
  - changelog
  - color-tokens
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - image-name
  - input-naming
  - interaction-tests
  - spacing-tokens
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - translatable-text
  - typography-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/storefront#src/components/PromoBanner.vue:PromoBanner
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/StepperConfigurationItemView.swift:StepperConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Type/SliderConfigurationItemView.swift:SliderConfigurationItemView
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Configuration/View/Item/Custom/DynamicTypeConfigurationItemView.swift:DynamicTypeConfigurationItemView
  - leboncoin/spark-android#spark-core/src/commonMain/kotlin/com/adevinta/spark/tokens/Color.kt:ColorItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 354db6f235fa
---

# QuantityStepper

[← all components](../../README.md) · 60.3 · swiftui · acme/ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title QuantityStepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["QuantityStepper"]{0.529, 0.105, 0.786, 0.563, 0.308, 1.000, 1.000, 1.000, 0.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 · 1 could not be checked | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 6 | 11%, below threshold |
| API Design | 0.10 | 70% | 4 of 6 | 79% |
| Documentation | 0.10 | 70% | 3 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Image names | Accessibility | 0% | Every image has a name assistive technology can announce. | Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: value (ref). |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).

## What it renders

6 elements, nested 3 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
HStack       4 styles, 4 hardcoded
├─ Button
│  └─ Image
├─ Text      text from computed  ·  2 styles, 1 hardcoded
└─ Button
   └─ Image
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **HStack** — 4 hardcoded style values that could come from design tokens.
- (!) **Button** — Interactive, with no accessible name.
- (~) **Text** — 1 hardcoded style value that could come from design tokens.
- (!) **Button** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title QuantityStepper
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    QuantityStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    PromoBanner: [0.82, 0.45]
    StepperConfigurationItemView: [0.68, 0.84]
    SliderConfigurationItemView: [0.54, 0.79]
    DynamicTypeConfigurationItemView: [0.40, 0.77]
    ColorItem: [0.32, 0.30]
    SwitchUIView: [0.24, 0.40]
    ProgressTrackerIndicatorUIControl: [0.22, 0.62]
    ToggleConfigurationItemView: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.36 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.36 | 1 | [StepperConfigurationItemView](../leboncoin-spark-ios/sparkdemo-stepperconfigurationitemview.md) |
| 0.37 | 1 | [SliderConfigurationItemView](../leboncoin-spark-ios/sparkdemo-sliderconfigurationitemview.md) |
| 0.38 | 1 | [DynamicTypeConfigurationItemView](../leboncoin-spark-ios/sparkdemo-dynamictypeconfigurationitemview.md) |
| 0.38 | 1 | [ColorItem](../leboncoin-spark-android/spark-core-coloritem.md) |
| 0.39 | 1 | [SwitchUIView](../leboncoin-spark-ios/spark-switchuiview.md) |
| 0.39 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.39 | 1 | [ToggleConfigurationItemView](../leboncoin-spark-ios/sparkdemo-toggleconfigurationitemview.md) |
| 0.40 | 1 | [ThemeSwitcher](../huntabyte-bits-ui/docs-themeswitcher.md) |
| 0.40 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.41 | 1 | [ColorItemView](../leboncoin-spark-ios/sparkdemo-coloritemview.md) |
| 0.41 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.41 | 1 | [BadgeUIView](../leboncoin-spark-ios/spark-badgeuiview.md) |
| 0.41 | 1 | [SnackbarUIView](../leboncoin-spark-ios/spark-snackbaruiview.md) |
| 0.41 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.41 | 1 | [Badge](../acmekit/sources-badge.md) |
| 0.41 | 1 | [EdgeToEdgeExample](../leboncoin-spark-android/spark-catalog-edgetoedgeexample.md) |
| 0.41 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.41 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.41 | 1 | [DropShadowItemView](../leboncoin-spark-ios/sparkdemo-dropshadowitemview.md) |
| 0.41 | 1 | [FileUploadPreviewFileViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewfileviewer.md) |
| 0.41 | 2 | [ProgressTrackerHorizontalView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerhorizontalview.md), [ProgressTrackerVerticalView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerverticalview.md) |
| 0.42 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.42 | 1 | [ShakeErrorExample](../leboncoin-spark-android/spark-catalog-shakeerrorexample.md) |
| 0.42 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.42 | 1 | [SparkUISwitch](../leboncoin-spark-ios/spark-sparkuiswitch.md) |
| 0.42 | 1 | [WipIllustration](../leboncoin-spark-android/spark-catalog-wipillustration.md) |
| 0.42 | 1 | [EmptyExamplesState](../leboncoin-spark-android/spark-catalog-emptyexamplesstate.md) |
| 0.42 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.42 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.42 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.42 | 3 | [PulseColorsExample](../leboncoin-spark-android/spark-catalog-pulsecolorsexample.md), [PulseShapesExample](../leboncoin-spark-android/spark-catalog-pulseshapesexample.md), [PulseTimingExample](../leboncoin-spark-android/spark-catalog-pulsetimingexample.md) |
| 0.42 | 1 | [ShakePresetsExample](../leboncoin-spark-android/spark-catalog-shakepresetsexample.md) |
| 0.42 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.42 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Sources/AcmeUI/QuantityStepper.swift`
- Read on 2026-12-02
- Fingerprint `354db6f235fa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
