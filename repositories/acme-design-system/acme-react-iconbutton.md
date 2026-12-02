---
component: acme/design-system#src/IconButton/IconButton.tsx:IconButton
name: IconButton
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.4.0
score: 61.96
dimensions:
  accessibility: 0.8421
  api-design: 0.6945
  code-quality: 1
  composition: 0.625
  dependencies: 1
  documentation: 0.1857
  i18n: 1
  performance: 0.9995
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 0.4204
  versioning: null
findings: 17
failing:
  - border-tokens
  - color-tokens
  - component-description
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - input-naming
  - labels-from-page
  - spacing-tokens
  - state-coverage
  - style-overrides
  - test-existence
  - theme-compatibility
  - token-resolution-safety
  - usage-examples
  - usage-guidance
similar:
  - acme/storefront#src/components/AppButton.vue:AppButton
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/UIKit/Main/ButtonMainUIView.swift:ButtonMainUIView
  - acme/design-system#feature-react-composition/src/Button/Button.tsx:Button
  - acme/design-system#src/Button/Button.tsx:Button
  - leboncoin/spark-web#packages/components/src/carousel/CarouselPageIndicator.tsx:Carousel.PageIndicator
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: df6dd835ea24
---

# IconButton

[← all components](../../README.md) · 62.0 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title IconButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["IconButton"]{0.842, 0.420, 0.695, 0.186, 0.000, 1.000, 1.000, 1.000, 1.000, 0.500, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 84% |
| Design Token Compliance | 0.12 | 60% | 1 of 6 | 42%, below threshold |
| API Design | 0.10 | 70% | 2 of 5 | 69%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 19%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 6 of 6 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Token resolution safety | Design Token Compliance | 0% | Every token the component references renders something sensible if the token is missing. | 5 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 40% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: variant, disabled, onClick. |
| Border tokens | Design Token Compliance | 50% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Input naming | API Design | 50% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot). |
| Theme compatibility | Design Token Compliance | 50% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Color tokens | Design Token Compliance | 57% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Input defaults | API Design | 67% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button  text from prop  ·  aria-label="(dynamic)"  ·  5 styles, 4 hardcoded
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — 4 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title IconButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    IconButton · acme/react: [0.93, 0.50] radius: 8, color: #1a7f37
    AppButton: [0.82, 0.54]
    ButtonMainUIView: [0.71, 0.59]
    Button · fixture/feature-react-composition: [0.62, 0.71]
    Button · acme/react: [0.32, 0.86]
    Carousel.PageIndicator: [0.32, 0.76]
    SliderHandleUIControlDeprecated: [0.19, 0.55]
    Button · fixture/calibration-react: [0.12, 0.90]
    TextFieldClearButton: [0.08, 0.52]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.33 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.33 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.35 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.35 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.36 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.36 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.36 | 1 | [TextFieldClearButton](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.36 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.36 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.36 | 2 | [FilledIconButton](../leboncoin-spark-android/spark-fillediconbutton.md), [FilledTonalIconButton](../leboncoin-spark-android/spark-filledtonaliconbutton.md) |
| 0.37 | 1 | [ExternalOverlayTrigger](../rhodist-pilot-primitives/repo-storybook-externaloverlaytrigger.md) |
| 0.37 | 1 | [OutlinedIconButton](../leboncoin-spark-android/spark-outlinediconbutton.md) |
| 0.37 | 1 | [RovingFocusToggle](../rhodist-pilot-primitives/repo-ssr-testing-rovingfocustoggle.md) |
| 0.37 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.38 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.38 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.39 | 1 | [IconButton · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.39 | 1 | [SparkTextLink](../leboncoin-spark-ios/sparkcomponenttextlink-sparktextlink.md) |
| 0.39 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.39 | 1 | [ExtendedFloatingActionButton](../leboncoin-spark-android/spark-extendedfloatingactionbutton.md) |
| 0.39 | 1 | [SparkChip](../leboncoin-spark-android/spark-sparkchip.md) |
| 0.39 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.39 | 1 | [MenuTrigger](fixture-feature-barrel-compound-menutrigger.md) |
| 0.39 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.39 | 2 | [SparkButtonPrimary](../leboncoin-spark-android/spark-sparkbuttonprimary.md), [SparkButtonSecondary](../leboncoin-spark-android/spark-sparkbuttonsecondary.md) |
| 0.39 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.39 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.39 | 1 | [TabItemViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.39 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.39 | 1 | [SparkButtonAi](../leboncoin-spark-android/spark-sparkbuttonai.md) |
| 0.39 | 1 | [SparkButtonGhost](../leboncoin-spark-android/spark-sparkbuttonghost.md) |
| 0.39 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.39 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.40 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.40 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.40 | 1 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/IconButton/IconButton.tsx`
- Read on 2026-12-02
- Fingerprint `df6dd835ea24`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
