---
name: WaSlider
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/slider/slider.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 70.86
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - locale aware formatting
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - small files
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaSlider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaSlider
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaSlider"]{0.8800, 1.0000, 0.8161, 0.2857, 0.8308, 0.1667, 0.5392, 0.5000, 0.3809, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 114.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 78.7 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 19.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Local formats.** Dates, numbers or currency appear in one format for every reader. Format them for the reader's language and region. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 33 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 759 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `slider.ts:144`: Unexpected constant nullishness on the left-hand side of a "??" expression

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withHint / withLabel / withMarkers / withTooltip. Combine them into a single input that lists the options. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint. Add a type to each one. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaSlider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaSlider: [0.93, 0.50] radius: 8, color: #1a7f37
    WaRating: [0.52, 0.54]
    Slider · naive-ui: [0.51, 0.29]
    RatingGroup: [0.48, 0.49]
    WaColorPicker: [0.44, 0.52]
    SliderThumbTrigger: [0.44, 0.53]
    RangeSlider: [0.34, 0.77]
    Slider · spark: [0.34, 0.73]
    SparkRangeSlider: [0.34, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaRating](awesome-me-webawesome-warating.md) | @awesome.me/webawesome | Lit | 73.4 | Both are sliders. Both have a slider that can be read-only, respond to keys, carry a label and take focus. | Only this one has a slider that can carry a description, describe its value in words and react to focus. Only WaRating has a slider that can be pressed, react to hover and change a value. |
| [Slider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-slider.md) | naive-ui | Vue | 58.0 | Both are sliders. Both have a slider that can react to focus, run in a set direction, take focus and be disabled. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only Slider · naive-ui can appear elsewhere on the page, and has a slider that can react to hover and show content. |
| [RatingGroup](../rhodist-pilot-bits-ui/bits-ui-ratinggroup.md) | bits-ui | Svelte | 70.4 | Both are sliders. Both have a slider that can describe its value in words, respond to keys, run in a set direction and carry a label. | Only this one has a slider that can carry a description, be read-only and react to focus. Only RatingGroup has a slider that can be required, react to hover and show content. |
| [WaColorPicker](awesome-me-webawesome-wacolorpicker.md) | @awesome.me/webawesome | Lit | 72.2 | Both are sliders. Both have a slider that can respond to keys, run in a set direction, carry a label and take focus. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only WaColorPicker has an application that can carry a label, take focus and respond to keys. |
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 72.6 | Both are sliders. Both have a slider that can react to focus, run in a set direction, carry a label and take focus. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only SliderThumbTrigger has a slider that can show content and change a value, and has a slider in text. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can be disabled, keep a value within limits and hold a value, and have room for content in a slider. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only RangeSlider has a slider that can show content, move in steps and change a value. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can be disabled, keep a value within limits and hold a value, and have room for content in a slider. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only Slider · spark has a slider that can show content, move in steps and change a value. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can be disabled, keep a value within limits and hold a value, and have room for content in a slider. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only SparkRangeSlider has a slider that can show content, move in steps and change a value. |
