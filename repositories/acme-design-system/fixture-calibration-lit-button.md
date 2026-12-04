---
component: acme/design-system#calibration-lit/src/Button/Button.ts:Button
name: Button
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.1.0
score: 95.11
dimensions:
  accessibility: 0.8636
  api-design: 1
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 1
  i18n: 1
  performance: 1
  resilience: 1
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: null
findings: 4
failing:
  - edge-case-coverage
  - import-hygiene
  - labels-from-page
  - visual-regression-baseline
similar:
  - acme/design-system#calibration-webcomponents/src/Button/Button.ts:Button
  - acme/design-system#calibration-angular/src/button/button.component.ts:Button
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-svelte4/src/Button/Button.svelte:Button
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: 652cc96eefe9
---

# Button

[← all components](../../README.md) · 95.1 · lit · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Button
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Button"]{0.864, 1.000, 1.000, 1.000, 0.831, 1.000, 0.917, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 8 of 8 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 7 of 7 | 100% |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 1 of 1 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 2 of 2 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there; in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).

## What it renders

4 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 2 places where it accepts other content. Read from the source code; the component was never run.

```text
button   onKeydown  ·  aria-busy="(dynamic)"  ·  aria-label="(dynamic)"  ·  aria-pressed="(dynamic)"  ·  25 styles, 6 hardcoded
├─ span  when loading is true  ·  aria-hidden="true"
├─ slot  slot: icon
└─ slot  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — 6 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Button](fixture-calibration-webcomponents-button.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Button
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Button · fixture/calibration-lit +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · fixture/calibration-angular: [0.82, 0.51]
    Button · fixture/calibration-vue: [0.61, 0.54]
    Button · fixture/calibration-svelte4: [0.40, 0.54]
    Button · fixture/calibration-react: [0.27, 0.51]
    AppButton: [0.12, 0.10]
    Button · fixture/calibration-svelte: [0.11, 0.53]
    Button · fixture/scoring-button-good: [0.09, 0.55]
    Button · acme/react: [0.08, 0.47]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Button · @fixture/calibration-webcomponents](fixture-calibration-webcomponents-button.md) |
| 0.14 | 1 | [Button · @fixture/calibration-angular](fixture-calibration-angular-button.md) |
| 0.19 | 1 | [Button · @fixture/calibration-vue](fixture-calibration-vue-button.md) |
| 0.24 | 1 | [Button · @fixture/calibration-svelte4](fixture-calibration-svelte4-button.md) |
| 0.27 | 1 | [Button · @fixture/calibration-react](fixture-calibration-react-button.md) |
| 0.30 | 1 | [AppButton](../acme-storefront/acme-storefront-appbutton.md) |
| 0.30 | 1 | [Button · @fixture/calibration-svelte](fixture-calibration-svelte-button.md) |
| 0.31 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.31 | 1 | [Button · @acme/react](acme-react-button.md) |
| 0.34 | 1 | [Button · acme-button-views](acme-button-views-button.md) |
| 0.35 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.36 | 1 | [Button · AcmeButtonUIKit](acmebuttonuikit-button.md) |
| 0.37 | 1 | [Button · AcmeButton](acmebutton-button.md) |
| 0.40 | 1 | [Button · @fixture/feature-react-composition](fixture-feature-react-composition-button.md) |
| 0.40 | 1 | [Callout](fixture-feature-vue-scss-callout.md) |
| 0.41 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.41 | 1 | [Button · acme-button](acme-button-button.md) |
| 0.42 | 1 | [TabItemUIView](../leboncoin-spark-ios/spark-tabitemuiview.md) |
| 0.43 | 1 | [Field](fixture-feature-lit-base-class-field.md) |
| 0.43 | 1 | [CartBadge](../acme-storefront/acme-storefront-cartbadge.md) |
| 0.43 | 1 | [IconButton](acme-react-iconbutton.md) |
| 0.43 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.43 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.43 | 1 | [PromoBanner](../acme-storefront/acme-storefront-promobanner.md) |
| 0.43 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.44 | 1 | [Toggle · @fixture/feature-angular-host](fixture-feature-angular-host-toggle.md) |
| 0.44 | 1 | [Toggle · @fixture/feature-webcomponents-host](fixture-feature-webcomponents-host-toggle.md) |
| 0.44 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.44 | 1 | [WaStep](../shoelace-style-webawesome/awesome-me-webawesome-wastep.md) |
| 0.45 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.45 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.45 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.45 | 1 | [Carousel.PageIndicator](../leboncoin-spark-web/spark-ui-components-carousel-pageindicator.md) |
| 0.45 | 1 | [SparkUIButton](../leboncoin-spark-ios/spark-sparkuibutton.md) |
| 0.45 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.45 | 1 | [SparkUITextLink](../leboncoin-spark-ios/spark-sparkuitextlink.md) |
| 0.45 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.45 | 1 | [ButtonContainerView](../leboncoin-spark-ios/sparkcomponentbutton-buttoncontainerview.md) |
| 0.46 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.46 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |

## Where these numbers came from

- Source: `calibration-lit/src/Button/Button.ts`
- Read on 2026-12-04
- Fingerprint `652cc96eefe9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
