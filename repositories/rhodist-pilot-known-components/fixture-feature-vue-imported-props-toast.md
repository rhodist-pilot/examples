---
name: Toast
repository: rhodist-pilot/known-components
source: feature-vue-imported-props/src/Toast/Toast.vue
framework: Vue
written or installed: written
owner: none
score: 86.12
findings:
  - border tokens
  - color tokens
  - component description
  - edge case coverage
  - few hardcoded values
  - input documentation
  - interaction tests
  - semantic elements
  - spacing tokens
  - theme compatibility
  - token resolution safety
  - translatable text
  - visual regression baseline
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Toast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Toast"]{0.9464, 0.6971, 1.0000, 0.7292, 0.5692, 1.0000, 1.0000, 1.0000, 0.7143, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 9 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Border tokens.** Replace hardcoded border properties with border tokens. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Color tokens.** Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (3 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onDismiss, onExpire. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toast: [0.93, 0.50] radius: 8, color: #1a7f37
    Banner: [0.54, 0.33]
    ComboboxEmpty: [0.51, 0.51]
    ComboboxStatus: [0.51, 0.51]
    FilterDropdownEmpty: [0.51, 0.24]
    MenuEmpty: [0.51, 0.51]
    SliderValue: [0.51, 0.45]
    Slider.Value: [0.51, 0.32]
    WaRandomContent: [0.51, 0.24]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Banner](../vendor-ui-kit/vendor-ui-kit-banner.md) | @vendor/ui-kit | React | 76.1 | Both are statuses. Both have a button that can carry a label and be pressed, have text that can show content, and have a button in a status. | Only this one has a status that can announce changes and show content, and has room for content in a status. Only Banner has room for content in text. |
| [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. |
| [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. |
| [FilterDropdownEmpty](../mui-base-ui/base-ui-react-filterdropdownempty.md) | @base-ui/react | React | 70.5 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. |
| [MenuEmpty](../mui-base-ui/base-ui-react-menuempty.md) | @base-ui/react | React | 86.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. |
| [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) | @base-ui/react | React | 83.1 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. |
| [Slider.Value](../rhodist-pilot-spark-web/spark-ui-components-slider-value.md) | @spark-ui/components | React | 75.3 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. Only Slider.Value has room for content. |
| [WaRandomContent](../rhodist-pilot-webawesome/awesome-me-webawesome-warandomcontent.md) | @awesome.me/webawesome | Lit | 70.6 | Both are statuses. Both have a status that can announce changes and show content. | Only this one has a button that can carry a label and be pressed, and has text that can show content. Only WaRandomContent has room for content. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
