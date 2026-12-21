---
name: Slider
repository: rhodist-pilot/naive-ui
source: src/slider/src/Slider.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 58.04
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form field name
  - form integration
  - input defaults
  - input documentation
  - locale aware formatting
  - null tolerance
  - semantic elements
  - simple functions
  - small files
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Slider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Slider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Slider"]{0.6818, 1.0000, 0.6109, 0.2143, 0.0000, 0.5000, 0.6011, 1.0000, 0.0000, 0.7500, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, defaultValue, marks, disabled, formatTooltip, keyboard, min, max, step, range, value, placement, showTooltip, tooltip, vertical, reverse, onUpdate:value, onUpdateValue, onDragstart, onDragend. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 158.3 KB of code from outside its repository, most of it from lodash-es, vueuc, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 53687 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 101. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 836 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: to, defaultValue, marks, disabled, formatTooltip, step, value, placement, showTooltip, onUpdate:value, onUpdateValue, onDragstart, onDragend. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["VBinder"] --> c["Slider"]
  p1["VFollower"] --> c
  p2["VTarget"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Slider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Slider · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderThumbTrigger: [0.54, 0.72]
    RatingGroup: [0.51, 0.71]
    WaSlider: [0.51, 0.71]
    WaRating: [0.47, 0.76]
    RangeSlider: [0.47, 0.97]
    Slider · spark: [0.47, 0.94]
    SparkRangeSlider: [0.47, 0.88]
    SparkSlider: [0.47, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 71.5 | Both are sliders. Both have a slider that can react to focus, run in a set direction, take focus and show content. | Only this one can appear elsewhere on the page, and has a slider that can react to hover and be disabled. Only SliderThumbTrigger has a slider that can carry a label and change a value. |
| [RatingGroup](../rhodist-pilot-bits-ui/bits-ui-ratinggroup.md) | bits-ui | Svelte | 70.4 | Both are sliders. Both have a slider that can react to hover, run in a set direction, take focus and show content. | Only this one can appear elsewhere on the page and be pressed, and has a slider that can react to focus. Only RatingGroup has a slider that can be required, describe its value in words and carry a label. |
| [WaSlider](../rhodist-pilot-webawesome/awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 70.9 | Both are sliders. Both have a slider that can react to focus, run in a set direction, take focus and be disabled. | Only this one can appear elsewhere on the page, and has a slider that can react to hover and show content. Only WaSlider has a slider that can carry a description, be read-only and describe its value in words. |
| [WaRating](../rhodist-pilot-webawesome/awesome-me-webawesome-warating.md) | @awesome.me/webawesome | Lit | 73.4 | Both are sliders. Both have a slider that can react to hover, take focus, be disabled and keep a value within limits. | Only this one has a slider that can react to focus, run in a set direction and show content. Only WaRating has a slider that can be read-only, carry a label and change a value. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only RangeSlider has a slider that can move in steps and change a value. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only Slider · spark has a slider that can move in steps and change a value. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only SparkRangeSlider has a slider that can move in steps and change a value. |
| [SparkSlider](../rhodist-pilot-spark-android/spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only SparkSlider has a slider that can move in steps and change a value. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
