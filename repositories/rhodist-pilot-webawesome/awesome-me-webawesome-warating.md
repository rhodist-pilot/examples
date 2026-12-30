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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 156.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 30.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: role. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: label, role. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaRating
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaRating: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSlider: [0.52, 0.48]
    Slider · naive-ui: [0.47, 0.24]
    RatingGroup: [0.46, 0.45]
    RangeSlider · material3: [0.44, 0.55]
    Slider · material3: [0.44, 0.53]
    SliderThumbTrigger: [0.41, 0.49]
    RangeSlider · spark: [0.41, 0.73]
    Slider · spark: [0.41, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaSlider](awesome-me-webawesome-waslider.md) | @awesome.me/webawesome | Lit | 72.0 | Both are sliders. Both have a slider that can be read-only, respond to keys, carry a label and take focus. | Only this one has a slider that can be pressed, react to hover and change a value. Only WaSlider has a slider that can carry a description, describe its value in words and react to focus. |
| [Slider · naive-ui](../rhodist-pilot-naive-ui/naive-ui-slider.md) | naive-ui | Vue | 58.0 | Both are sliders. Both have a slider that can react to hover, take focus, be disabled and keep a value within limits. | Only this one has a slider that can be read-only, carry a label and change a value. Only Slider · naive-ui has a slider that can react to focus, run in a set direction and show content. |
| [RatingGroup](../rhodist-pilot-bits-ui/bits-ui-ratinggroup.md) | bits-ui | Svelte | 70.4 | Both are sliders. Both have a slider that can react to hover, respond to keys, carry a label and take focus. | Only this one has a slider that can be pressed and be read-only, and has text in a slider. Only RatingGroup has a slider that can be required, describe its value in words and run in a set direction. |
| [RangeSlider · material3](../compose-material3/material3-rangeslider.md) | material3 | Jetpack Compose | 76.3 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only RangeSlider · material3 has a slider that can move in steps. |
| [Slider · material3](../compose-material3/material3-slider.md) | material3 | Jetpack Compose | 75.2 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only Slider · material3 has a slider that can move in steps. |
| [SliderThumbTrigger](../rhodist-pilot-primitives/radix-ui-react-slider-sliderthumbtrigger.md) | @radix-ui/react-slider | React | 72.6 | Both are sliders. Both have a slider that can carry a label, take focus, change a value and keep a value within limits. | Only this one has a slider that can be pressed, be read-only and react to hover. Only SliderThumbTrigger has a slider that can react to focus, run in a set direction and show content. |
| [RangeSlider · spark](../rhodist-pilot-spark-android/spark-rangeslider.md) | spark | Jetpack Compose | 87.3 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only RangeSlider · spark has a slider that can show content and move in steps, and has room for content in a slider. |
| [Slider · spark](../rhodist-pilot-spark-android/spark-slider.md) | spark | Jetpack Compose | 84.5 | Both are sliders. Both have a slider that can be disabled, change a value, keep a value within limits and hold a value. | Only this one has a slider that can be pressed, be read-only and react to hover. Only Slider · spark has a slider that can show content and move in steps, and has room for content in a slider. |
