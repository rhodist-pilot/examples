---
component: leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Common/Toast/ToastView.swift:ToastView
name: ToastView
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 67
dimensions:
  accessibility: null
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.2857
  i18n: 0.3333
  performance: 1
  resilience: null
  security: 1
  testing: 0.92
  token-compliance: 0.3171
  versioning: null
findings: 12
failing:
  - border-tokens
  - color-tokens
  - component-description
  - composed-content
  - element-access
  - input-documentation
  - spacing-tokens
  - style-overrides
  - text-overflow-handling
  - theme-compatibility
  - translatable-text
  - usage-examples
similar:
  - sveltejs/kit#tests/src/tests/utilities/bits-config/direction-probe.svelte:DirectionProbe
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/configurator/samples/divider/DivivderConfigurator.kt:TextComposable
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/themes/ThemePicker.kt:SectionHeader
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/divider/Divider.kt:TextComposable
  - leboncoin/spark-ios#Modules/Components/FormField/Sources/Core/View/UIKit/FormFieldUIView.swift:A11YLabel
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 8c237d9162a3
---

# ToastView

[← all components](../../README.md) · 67.0 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ToastView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ToastView"]{0.317, 0.750, 0.286, 0.920, 1.000, 1.000, 1.000, 0.333, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 2 of 6 | 32%, below threshold |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 3 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 4 of 4 | 92% |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 1 of 3 | 33%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded border properties with border tokens. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Color tokens | Design Token Compliance | 50% | Every color value that a design token could carry comes from a token or a variable, never a literal. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Text  text from computed  ·  12 styles, 7 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **Text** — 7 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ToastView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ToastView: [0.93, 0.50] radius: 8, color: #1a7f37
    DirectionProbe: [0.82, 0.73]
    TextComposable · spark-catalog: [0.78, 0.44]
    SectionHeader: [0.59, 0.47]
    TextComposable · spark: [0.48, 0.85]
    A11YLabel: [0.40, 0.80]
    Label +1 tied: [0.18, 0.90]
    SwitchThumb: [0.11, 0.10]
    ComboboxInternalDismissButton: [0.08, 0.81]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.21 | 1 | [TextComposable · spark-catalog](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.22 | 1 | [SectionHeader](../leboncoin-spark-android/spark-catalog-sectionheader.md) |
| 0.22 | 1 | [TextComposable · spark](../leboncoin-spark-android/spark-textcomposable.md) |
| 0.23 | 1 | [A11YLabel](spark-a11ylabel.md) |
| 0.23 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.24 | 1 | [SwitchThumb](../radix-ui-primitives/radix-ui-react-switch-switchthumb.md) |
| 0.24 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.24 | 1 | [HelperText](../leboncoin-spark-android/spark-catalog-helpertext.md) |
| 0.24 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.25 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.25 | 3 | [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-checkboxexamples-cec96b75-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-examples-samples-toggles-radiobuttonexamples-dc630b69-cardtexts.md), [CardTexts · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-examples-samples-toggles-switchexamples-3c179788-cardtexts.md) |
| 0.25 | 1 | [Avatar](../acme-design-system/acme-react-avatar.md) |
| 0.25 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.25 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.26 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.26 | 1 | [EnergyRatingExample](../leboncoin-spark-android/spark-catalog-energyratingexample.md) |
| 0.26 | 1 | [SingleNumber](../ant-design-ant-design/antd-singlenumber.md) |
| 0.26 | 1 | [MultiRowExample](../leboncoin-spark-android/spark-catalog-multirowexample.md) |
| 0.26 | 1 | [PriceTag](../acme-storefront/acme-storefront-pricetag.md) |
| 0.27 | 1 | [AppIcon](../leboncoin-spark-android/spark-catalog-appicon.md) |
| 0.27 | 2 | [SliderRange](../radix-ui-primitives/radix-ui-react-slider-sliderrange.md), [SliderTrack](../radix-ui-primitives/radix-ui-react-slider-slidertrack.md) |
| 0.27 | 1 | [FilterExample](../leboncoin-spark-android/spark-catalog-filterexample.md) |
| 0.27 | 1 | [RatingStarsUIStackView](spark-ratingstarsuistackview.md) |
| 0.27 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.27 | 1 | [SingleRowExample](../leboncoin-spark-android/spark-catalog-singlerowexample.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slider-page-page.md) |
| 0.27 | 1 | [DevModeView](sparkdemo-devmodeview.md) |
| 0.27 | 1 | [FileUploadComponentView](sparkdemo-fileuploadcomponentview.md) |
| 0.27 | 1 | [P](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.28 | 2 | [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-catalog-configurator-samples-card-cardconfigurator-6ab910b9-cardcontent.md), [CardContent · spark-catalog](../leboncoin-spark-android/spark-catalog-samples-card-cardhighlightedconfigurator-5648b5e4-cardcontent.md) |
| 0.28 | 1 | [BenchmarkExampleItem](../leboncoin-spark-android/catalog-benchmarkexampleitem.md) |
| 0.28 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.28 | 1 | [Blockquote](../tusen-ai-naive-ui/naive-ui-blockquote.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Demo/Sources/Core/Scene/Components/Common/Toast/ToastView.swift`
- Read on 2026-12-04
- Fingerprint `8c237d9162a3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
