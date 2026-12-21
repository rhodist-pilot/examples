---
name: WaRating
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/rating/rating.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.4
findings:
  - changelog
  - composed content
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - loading state handling
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - state coverage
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

# WaRating

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaRating
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaRating"]{0.8929, 1.0000, 0.9111, 0.4762, 0.5692, 0.1667, 0.8167, 0.5000, 0.5000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 156226 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 30949 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: role. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: label, role. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaRating
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaRating: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSlider: [0.52, 0.46]
    Slider · naive-ui: [0.47, 0.24]
    RatingGroup: [0.46, 0.45]
    RangeSlider · material3: [0.44, 0.55]
    Slider · material3: [0.44, 0.53]
    SliderThumbTrigger: [0.41, 0.47]
    RangeSlider · spark: [0.41, 0.73]
    Slider · spark: [0.41, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaSlider](awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 70.9 | Both are sliders. Both have a slider that can be read-only, respond to keys, carry a label and take focus. | Only this one has a slider that can be pressed, react to hover and change a value. Only WaSlider has a slider that can carry a description, describe its value in words and react to focus. |
| [Slider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-slider.md) | naive-ui | Vue | 58.0 | Both are sliders. Both have a slider that can react to hover, take focus, be disabled and keep a value within limits. | Only this one has a slider that can be read-only, carry a label and change a value. Only Slider · naive-ui has a slider that can react to focus, run in a set direction and show content. |
| [RatingGroup](../rhodist-pilot-bits-ui/bits-ui-ratinggroup.md) | bits-ui | Svelte | 70.4 | Both are sliders. Both have a slider that can react to hover, respond to keys, carry a label and take focus. | Only this one has a slider that can be pressed and be read-only, and has text in a slider. Only RatingGroup has a slider that can be required, describe its value in words and run in a set direction. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only RangeSlider · material3 has a slider that can move in steps. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only Slider · material3 has a slider that can move in steps. |
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 71.5 | Both are sliders. Both have a slider that can carry a label, take focus, change a value and keep a value within limits. | Only this one has a slider that can be pressed, be read-only and react to hover. Only SliderThumbTrigger has a slider that can react to focus, run in a set direction and show content. |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only RangeSlider · spark has a slider that can show content and move in steps, and has room for content in a slider. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only Slider · spark has a slider that can show content and move in steps, and has room for content in a slider. |
