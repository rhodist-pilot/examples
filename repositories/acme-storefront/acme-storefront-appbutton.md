---
component: acme/storefront#src/components/AppButton.vue:AppButton
name: AppButton
repository: acme/storefront
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 65.37
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 1
  resilience: 1
  security: 1
  testing: 0.3077
  token-compliance: 0.06
  versioning: null
findings: 17
failing:
  - accessibility-tests
  - border-tokens
  - changelog
  - color-tokens
  - component-description
  - edge-case-coverage
  - few-hardcoded-values
  - input-documentation
  - interaction-tests
  - spacing-tokens
  - state-coverage
  - text-overflow-handling
  - theme-compatibility
  - typography-tokens
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#src/Button/Button.tsx:Button
  - acme/design-system#calibration-vue/src/Button/Button.vue:Button
  - acme/design-system#calibration-react/src/Button/Button.tsx:Button
  - acme/design-system#calibration-lit/src/Button/Button.ts:Button
  - acme/design-system#calibration-webcomponents/src/Button/Button.ts:Button
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 37f8d35d7ac6
---

# AppButton

[← all components](../../README.md) · 65.4 · vue · acme/storefront

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AppButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["AppButton"]{1.000, 0.060, 1.000, 0.000, 0.308, 1.000, 1.000, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 0 of 6 | 6%, below threshold |
| API Design | 0.10 | 70% | 6 of 6 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Border tokens | Design Token Compliance | 0% | Every border value that a design token could carry comes from one. | Replace hardcoded border properties with border tokens. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: variant, disabled, loading, onClick. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Spacing tokens | Design Token Compliance | 0% | Every spacing value that a design token could carry comes from one. | Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default, loading. |
| Text overflow | Internationalization | 0% | Every text element copes with text longer than it was designed for. | Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Typography tokens | Design Token Compliance | 0% | Every typography value that a design token could carry comes from one. | Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Hardcoded values | Design Token Compliance | 48% | The component's styles carry few values that a token change cannot reach. | Reduce the total hardcoded style values (13 found). Each one is a value that cannot respond to a token change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
button   9 styles, 9 hardcoded
├─ span  when loading is true  ·  5 styles, 5 hardcoded
└─ slot  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — 9 hardcoded style values that could come from design tokens.
- (~) **span** — 5 hardcoded style values that could come from design tokens.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ProductCard](acme-storefront-productcard.md) | 61.0 |

## How it compares

```mermaid
quadrantChart
    title AppButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AppButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Button · acme/react: [0.82, 0.84]
    Button · fixture/calibration-vue: [0.75, 0.90]
    Button · fixture/calibration-react: [0.29, 0.87]
    Button · fixture/calibration-lit +1 tied: [0.22, 0.87]
    Button · fixture/calibration-svelte4: [0.20, 0.90]
    Button · fixture/calibration-angular: [0.16, 0.87]
    Button · fixture/feature-react-composition: [0.09, 0.67]
    IconButton: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Button · @acme/react](../acme-design-system/acme-react-button.md) |
| 0.24 | 1 | [Button · @fixture/calibration-vue](../acme-design-system/fixture-calibration-vue-button.md) |
| 0.30 | 1 | [Button · @fixture/calibration-react](../acme-design-system/fixture-calibration-react-button.md) |
| 0.30 | 2 | [Button · @fixture/calibration-lit](../acme-design-system/fixture-calibration-lit-button.md), [Button · @fixture/calibration-webcomponents](../acme-design-system/fixture-calibration-webcomponents-button.md) |
| 0.31 | 1 | [Button · @fixture/calibration-svelte4](../acme-design-system/fixture-calibration-svelte4-button.md) |
| 0.31 | 1 | [Button · @fixture/calibration-angular](../acme-design-system/fixture-calibration-angular-button.md) |
| 0.32 | 1 | [Button · @fixture/feature-react-composition](../acme-design-system/fixture-feature-react-composition-button.md) |
| 0.32 | 1 | [IconButton](../acme-design-system/acme-react-iconbutton.md) |
| 0.32 | 1 | [Button · @fixture/scoring-button-good](../acme-ui-components/fixture-scoring-button-good-button.md) |
| 0.34 | 1 | [ProgressTrackerIndicatorUIControl](../leboncoin-spark-ios/spark-progresstrackerindicatoruicontrol.md) |
| 0.34 | 1 | [AcmeButton](../acme-ios/acmeui-acmebutton.md) |
| 0.36 | 1 | [Button · AcmeButtonUIKit](../acme-design-system/acmebuttonuikit-button.md) |
| 0.37 | 1 | [Button · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-button.md) |
| 0.38 | 1 | [PromoBanner](acme-storefront-promobanner.md) |
| 0.38 | 1 | [Button · @fixture/calibration-svelte](../acme-design-system/fixture-calibration-svelte-button.md) |
| 0.38 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.38 | 1 | [ButtonMainUIView](../leboncoin-spark-ios/spark-buttonmainuiview.md) |
| 0.38 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.39 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.39 | 1 | [ClearButton](../leboncoin-spark-ios/sparkcomponentformfield-clearbutton.md) |
| 0.39 | 1 | [Button · acme-button-views](../acme-design-system/acme-button-views-button.md) |
| 0.40 | 1 | [Button · AcmeButton](../acme-design-system/acmebutton-button.md) |
| 0.40 | 1 | [Callout](../acme-design-system/fixture-feature-vue-scss-callout.md) |
| 0.40 | 1 | [NzModalClose](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodalclose.md) |
| 0.40 | 1 | [TextFieldIconButton](../leboncoin-spark-android/spark-textfieldiconbutton.md) |
| 0.41 | 1 | [BaseSparkButton](../leboncoin-spark-android/spark-basesparkbutton.md) |
| 0.41 | 1 | [ChipUIView](../leboncoin-spark-ios/spark-chipuiview.md) |
| 0.42 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.42 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.42 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.42 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.42 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.42 | 1 | [CustomColorItem](../leboncoin-spark-android/spark-catalog-customcoloritem.md) |
| 0.42 | 1 | [ColorTokenItem](../leboncoin-spark-android/spark-catalog-colortokenitem.md) |
| 0.42 | 1 | [CartBadge](acme-storefront-cartbadge.md) |
| 0.42 | 1 | [TextFieldClearButton](../leboncoin-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) |
| 0.42 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.42 | 1 | [TextLinkUIView](../leboncoin-spark-ios/spark-textlinkuiview.md) |
| 0.42 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/components/AppButton.vue`
- Read on 2026-12-02
- Fingerprint `37f8d35d7ac6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
