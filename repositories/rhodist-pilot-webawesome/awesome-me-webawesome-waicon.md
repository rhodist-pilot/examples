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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 120381 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23656 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Security

- **Markup written around the framework.** Write content through the framework rather than around it. Markup assigned straight into the render tree — an innerHTML write, a web view handed an HTML string — bypasses the framework's own injection safeguards. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### API Design

- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: label, library. _Effort: medium._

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
