---
name: WaIcon
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/icon/icon.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 71.44
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - loading state handling
  - no direct markup
  - no known vulnerabilities
  - semantic elements
  - simple functions
  - ssr compatibility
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

# WaIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaIcon"]{0.6667, 1.0000, 0.9111, 0.2857, 0.7400, 0.1667, 0.9042, 0.5000, 0.7500, 0.3750, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 120.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 23.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Security

- **HTML written directly.** The component writes HTML directly, skipping its framework's safety checks. Let the framework write the content. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### API Design

- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: label, library. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar.Image: [0.30, 0.67]
    Loading: [0.29, 0.55]
    Spin: [0.29, 0.46]
    AvatarImage: [0.26, 0.65]
    LogLoader: [0.25, 0.33]
    SparkUISnackbar: [0.23, 0.72]
    SparkUITag: [0.23, 0.75]
    SparkUIChip: [0.21, 0.72]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar.Image](../rhodist-pilot-spark-web/spark-ui-components-avatar-image.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, and have an image that can be hidden and carry a label. | Only this one has an icon that can draw a picture. Only Avatar.Image has an image that can load something and show an image or media. Not found in either: what it is for and what it is made of. |
| [Loading](../rhodist-pilot-naive-ui/naive-ui-loading.md) | naive-ui | Vue | 74.4 | Both can appear only sometimes, have an image that can carry a label, and have an icon that can draw a picture. | Only this one has an image that can be hidden. Only Loading can show content. Not found in this one: what it is for and what it is made of. |
| [Spin](../rhodist-pilot-naive-ui/naive-ui-spin.md) | naive-ui | Vue | 68.8 | Both can appear only sometimes, have an image that can carry a label, and have an icon that can draw a picture. | Only this one has an image that can be hidden. Only Spin can show content. Not found in this one: what it is for and what it is made of. Not found in Spin: what it is for. |
| [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) | @base-ui/react | React | 80.4 | Both can appear only sometimes, and have an image that can be hidden. | Only this one has an image that can carry a label, and has an icon that can draw a picture. Only AvatarImage has an image that can load something. Not found in this one: what it is for and what it is made of. |
| [LogLoader](../rhodist-pilot-naive-ui/naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have an image that can carry a label, and have an icon that can draw a picture. | Only this one has an image that can be hidden. Only LogLoader has text that can show content. Not found in this one: what it is for and what it is made of. Not found in LogLoader: what it is for. |
| [SparkUISnackbar](../rhodist-pilot-spark-ios/spark-sparkuisnackbar.md) | Spark | UIKit | 84.9 | Both have an image that can be hidden. | Only this one can appear only sometimes, has an image that can carry a label, and has an icon that can draw a picture. Only SparkUISnackbar has an image that can show an image or media, and has text that can be hidden. Not found in this one: what it is for and what it is made of. Not found in SparkUISnackbar: what it is for. |
| [SparkUITag](../rhodist-pilot-spark-ios/spark-sparkuitag.md) | Spark | UIKit | 86.2 | Both have an image that can be hidden. | Only this one can appear only sometimes, has an image that can carry a label, and has an icon that can draw a picture. Only SparkUITag has an image that can show an image or media, and has text that can be hidden. Not found in this one: what it is for and what it is made of. Not found in SparkUITag: what it is for. |
| [SparkUIChip](../rhodist-pilot-spark-ios/spark-sparkuichip.md) | Spark | UIKit | 84.8 | Both can carry a label, and have an image that can be hidden. | Only this one can appear only sometimes, has an image that can carry a label, and has an icon that can draw a picture. Only SparkUIChip has a button that can carry a label, has an image that can show an image or media, and has text that can be hidden. Not found in this one: what it is for and what it is made of. |
