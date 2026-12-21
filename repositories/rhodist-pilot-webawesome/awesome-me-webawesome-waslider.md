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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 114101 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 78.7 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 19163 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Locale-aware formatting.** Use locale-aware formatting APIs for dates, numbers and currency. A hardcoded format is correct in one locale and wrong in hundreds. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 33. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 759 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `slider.ts:144`: Unexpected constant nullishness on the left-hand side of a "??" expression

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withHint / withLabel / withMarkers / withTooltip. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: hint. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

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
    SliderThumbTrigger: [0.44, 0.51]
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
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 71.5 | Both are sliders. Both have a slider that can react to focus, run in a set direction, carry a label and take focus. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only SliderThumbTrigger has a slider that can show content and change a value, and has a slider in text. |
| [RangeSlider](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can be disabled, keep a value within limits and hold a value, and have room for content in a slider. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only RangeSlider has a slider that can show content, move in steps and change a value. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can be disabled, keep a value within limits and hold a value, and have room for content in a slider. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only Slider · spark has a slider that can show content, move in steps and change a value. |
| [SparkRangeSlider](../rhodist-pilot-spark-android/spark-sparkrangeslider.md) | spark | Jetpack Compose | 81.0 | Both are sliders. Both have a slider that can be disabled, keep a value within limits and hold a value, and have room for content in a slider. | Only this one has a slider that can carry a description, be read-only and describe its value in words. Only SparkRangeSlider has a slider that can show content, move in steps and change a value. |
