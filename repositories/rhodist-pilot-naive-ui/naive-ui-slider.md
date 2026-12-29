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
rhodist version: source-104857db1256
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

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: to, defaultValue, marks, disabled, formatTooltip, keyboard, min, max, step, range, value, placement, showTooltip, tooltip, vertical, reverse, onUpdate:value, onUpdateValue, onDragstart, onDragend. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 158.3 KB of code from outside its repository, mostly from lodash-es, vueuc, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 53.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 101 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 836 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: to, defaultValue, marks, disabled, formatTooltip, step, value, placement, showTooltip, onUpdate:value, onUpdateValue, onDragstart, onDragend. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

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
    SliderThumbTrigger: [0.54, 0.74]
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
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 72.6 | Both are sliders. Both have a slider that can react to focus, run in a set direction, take focus and show content. | Only this one can appear elsewhere on the page, and has a slider that can react to hover and be disabled. Only SliderThumbTrigger has a slider that can carry a label and change a value. |
| [RatingGroup](../rhodist-pilot-bits-ui/bits-ui-ratinggroup.md) | bits-ui | Svelte | 70.4 | Both are sliders. Both have a slider that can react to hover, run in a set direction, take focus and show content. | Only this one can appear elsewhere on the page and be pressed, and has a slider that can react to focus. Only RatingGroup has a slider that can be required, describe its value in words and carry a label. |
| [WaSlider](../rhodist-pilot-webawesome/awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 70.9 | Both are sliders. Both have a slider that can react to focus, run in a set direction, take focus and be disabled. | Only this one can appear elsewhere on the page, and has a slider that can react to hover and show content. Only WaSlider has a slider that can carry a description, be read-only and describe its value in words. |
| [WaRating](../rhodist-pilot-webawesome/awesome-me-webawesome-warating.md) | @awesome.me/webawesome | Lit | 73.4 | Both are sliders. Both have a slider that can react to hover, take focus, be disabled and keep a value within limits. | Only this one has a slider that can react to focus, run in a set direction and show content. Only WaRating has a slider that can be read-only, carry a label and change a value. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only RangeSlider has a slider that can move in steps and change a value. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only Slider · spark has a slider that can move in steps and change a value. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only SparkRangeSlider has a slider that can move in steps and change a value. |
| [SparkSlider](../rhodist-pilot-spark-android/spark-sparkslider.md) | spark | Jetpack Compose | 78.5 | Both are sliders. Both have a slider that can show content, be disabled, keep a value within limits and hold a value. | Only this one has a slider that can react to focus, react to hover and run in a set direction. Only SparkSlider has a slider that can move in steps and change a value. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
