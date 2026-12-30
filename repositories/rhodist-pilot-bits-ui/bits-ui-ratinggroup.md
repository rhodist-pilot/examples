---
name: RatingGroup
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/rating-group/components/rating-group.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 70.42
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RatingGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RatingGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["RatingGroup"]{0.8800, 1.0000, 0.6882, 0.2731, 0.0000, 0.7857, 0.9167, 1.0000, 0.7059, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: children, child, ref, id, aria-label. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 17 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 83.6 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["RatingGroupInput"] --> c["RatingGroup"]
```

## Similarity

```mermaid
quadrantChart
    title RatingGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RatingGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider · naive-ui: [0.51, 0.29]
    WaSlider: [0.48, 0.53]
    WaRating: [0.46, 0.55]
    RangeSlider: [0.43, 0.78]
    Slider · spark: [0.43, 0.74]
    SparkRangeSlider: [0.43, 0.68]
    SparkSlider: [0.43, 0.63]
    SliderThumbTrigger: [0.40, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Slider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-slider.md) | naive-ui | Vue | 58.0 | Both are sliders. Both have a slider that can react to hover, run in a set direction, take focus and show content. | Only this one has a slider that can be required, describe its value in words and carry a label. Only Slider · naive-ui can appear elsewhere on the page and be pressed, and has a slider that can react to focus. |
| [WaSlider](../rhodist-pilot-webawesome/awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 72.0 | Both are sliders. Both have a slider that can describe its value in words, respond to keys, run in a set direction and carry a label. | Only this one has a slider that can be required, react to hover and show content. Only WaSlider has a slider that can carry a description, be read-only and react to focus. |
| [WaRating](../rhodist-pilot-webawesome/awesome-me-webawesome-warating.md) | @awesome.me/webawesome | Lit | 73.4 | Both are sliders. Both have a slider that can react to hover, respond to keys, carry a label and take focus. | Only this one has a slider that can be required, describe its value in words and run in a set direction. Only WaRating has a slider that can be pressed and be read-only, and has text in a slider. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only RangeSlider has a slider that can move in steps. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only Slider · spark has a slider that can move in steps. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only SparkRangeSlider has a slider that can move in steps. |
| [SparkSlider](../rhodist-pilot-spark-android/spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only SparkSlider has a slider that can move in steps. |
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 72.6 | Both are sliders. Both have a slider that can run in a set direction, carry a label, take focus and show content. | Only this one has a slider that can be required, describe its value in words and react to hover. Only SliderThumbTrigger has a slider that can react to focus, and has a slider in text and text. |
