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
rhodist version: source-104857db1256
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

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 9 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Border tokens.** Some borders are hardcoded, so they won't change with the design system. Use design tokens for borders. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Color tokens.** Some colors are hardcoded, so they won't change with the design system. Use design tokens for colors. _Effort: small._
- **Hardcoded values.** The styles contain 3 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onDismiss, onExpire. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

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
