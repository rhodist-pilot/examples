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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, child, ref, id, aria-label. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 83.6 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
    WaSlider: [0.48, 0.51]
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
| [WaSlider](../rhodist-pilot-webawesome/awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 70.9 | Both are sliders. Both have a slider that can describe its value in words, respond to keys, run in a set direction and carry a label. | Only this one has a slider that can be required, react to hover and show content. Only WaSlider has a slider that can carry a description, be read-only and react to focus. |
| [WaRating](../rhodist-pilot-webawesome/awesome-me-webawesome-warating.md) | @awesome.me/webawesome | Lit | 73.4 | Both are sliders. Both have a slider that can react to hover, respond to keys, carry a label and take focus. | Only this one has a slider that can be required, describe its value in words and run in a set direction. Only WaRating has a slider that can be pressed and be read-only, and has text in a slider. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only RangeSlider has a slider that can move in steps. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only Slider · spark has a slider that can move in steps. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only SparkRangeSlider has a slider that can move in steps. |
| [SparkSlider](../rhodist-pilot-spark-android/spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can show content, be disabled, change a value and keep a value within limits. | Only this one has a slider that can be required, describe its value in words and react to hover. Only SparkSlider has a slider that can move in steps. |
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 72.6 | Both are sliders. Both have a slider that can run in a set direction, carry a label, take focus and show content. | Only this one has a slider that can be required, describe its value in words and react to hover. Only SliderThumbTrigger has a slider that can react to focus, and has a slider in text and text. |
