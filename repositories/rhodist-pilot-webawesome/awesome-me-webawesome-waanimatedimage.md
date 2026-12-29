---
name: WaAnimatedImage
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/animated-image/animated-image.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 69.17
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - interaction tests
  - labels from page
  - no known vulnerabilities
  - semantic elements
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaAnimatedImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaAnimatedImage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaAnimatedImage"]{0.8750, 1.0000, 1.0000, 0.2857, 0.3077, 0.1667, 0.9167, 0.5000, 0.6250, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 136.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaAnimatedImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaAnimatedImage: [0.93, 0.50] radius: 8, color: #1a7f37
    TextFieldClearButton: [0.46, 0.42]
    UpNavigationIcon: [0.44, 0.68]
    Button · fixture/calibration-angular: [0.44, 0.94]
    Button · fixture/calibration-lit: [0.44, 0.93]
    Button · fixture/calibration-react: [0.44, 0.96]
    Button · fixture/calibration-svelte: [0.44, 0.97]
    Button · fixture/calibration-svelte4: [0.44, 0.97]
    Button · fixture/calibration-vue: [0.44, 0.97]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TextFieldClearButton](../rhodist-pilot-spark-ios/sparkcomponenttextinput-textfieldclearbutton.md) | SparkComponentTextInput | SwiftUI | 64.3 | Both are buttons. Both have a button that can carry a label and be pressed, have an image that can show an image or media, and have an image in a button. | Only this one has an image that can be hidden and load something, and has a button that can stay pressed. |
| [UpNavigationIcon](../rhodist-pilot-spark-android/spark-upnavigationicon.md) | spark | Jetpack Compose | 80.0 | Both are buttons. Both have an image that can show an image or media and carry a label, have a button that can be pressed, and have an image in a button. | Only this one has an image that can be hidden and load something, and has a button that can stay pressed. |
| [Button · @fixture/calibration-angular](../rhodist-pilot-known-components/fixture-calibration-angular-button.md) | @fixture/calibration-angular | Angular | 95.8 | Both are buttons. Both have a button that can stay pressed, respond to keys, carry a label and be pressed. | Only this one has an image that can be hidden and load something, and has a button that can take focus. Only Button · @fixture/calibration-angular has a button that can show that it is busy and be disabled, and has text that can be hidden. |
| [Button · @fixture/calibration-lit](../rhodist-pilot-known-components/fixture-calibration-lit-button.md) | @fixture/calibration-lit | Lit | 95.1 | Both are buttons. Both have a button that can stay pressed, respond to keys, carry a label and be pressed. | Only this one has an image that can be hidden and load something, and has a button that can take focus. Only Button · @fixture/calibration-lit has a button that can show that it is busy and be disabled, and has text that can be hidden. |
| [Button · @fixture/calibration-react](../rhodist-pilot-known-components/fixture-calibration-react-button.md) | @fixture/calibration-react | React | 96.6 | Both are buttons. Both have a button that can stay pressed, respond to keys, carry a label and be pressed. | Only this one has an image that can be hidden and load something, and has a button that can take focus. Only Button · @fixture/calibration-react has a button that can show that it is busy and be disabled, and has text that can be hidden. |
| [Button · @fixture/calibration-svelte](../rhodist-pilot-known-components/fixture-calibration-svelte-button.md) | @fixture/calibration-svelte | Svelte | 97.2 | Both are buttons. Both have a button that can stay pressed, respond to keys, carry a label and be pressed. | Only this one has an image that can be hidden and load something, and has a button that can take focus. Only Button · @fixture/calibration-svelte has a button that can show that it is busy and be disabled, and has text that can be hidden. |
| [Button · @fixture/calibration-svelte4](../rhodist-pilot-known-components/fixture-calibration-svelte4-button.md) | @fixture/calibration-svelte4 | Svelte | 97.9 | Both are buttons. Both have a button that can stay pressed, respond to keys, carry a label and be pressed. | Only this one has an image that can be hidden and load something, and has a button that can take focus. Only Button · @fixture/calibration-svelte4 has a button that can show that it is busy and be disabled, and has text that can be hidden. |
| [Button · @fixture/calibration-vue](../rhodist-pilot-known-components/fixture-calibration-vue-button.md) | @fixture/calibration-vue | Vue | 97.9 | Both are buttons. Both have a button that can stay pressed, respond to keys, carry a label and be pressed. | Only this one has an image that can be hidden and load something, and has a button that can take focus. Only Button · @fixture/calibration-vue has a button that can show that it is busy and be disabled, and has text that can be hidden. |
