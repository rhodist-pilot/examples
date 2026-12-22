---
name: WaQrCode
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/qr-code/qr-code.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.23
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - labels from page
  - no known vulnerabilities
  - semantic elements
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

# WaQrCode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaQrCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaQrCode"]{0.6842, 1.0000, 0.8346, 0.2597, 0.7000, 0.1667, 0.9167, 0.5000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 63.4 KB of code from outside its repository, most of it from @konnorr/qr-creator. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: imagePadding. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: background, fill, label, value. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaQrCode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaQrCode: [0.93, 0.50] radius: 8, color: #1a7f37
    Sparkline: [0.64, 0.58]
    Loading: [0.52, 0.52]
    ActiveIcon: [0.40, 0.40]
    AppIcon: [0.40, 0.09]
    Icon · material3: [0.40, 0.78]
    Icon · spark-core: [0.40, 0.49]
    Illustration: [0.40, 0.71]
    IllustrationContent: [0.40, 0.12]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) | @vendor/chart-kit | React | 77.9 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only Sparkline can show content. |
| [Loading](../rhodist-pilot-naive-ui/naive-ui-loading.md) | naive-ui | Vue | 74.4 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only Loading can appear only sometimes, has an icon that can draw a picture, and has an icon in an image. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only ActiveIcon has an image that can show an image or media. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only AppIcon has an image that can show an image or media. |
| [Icon · material3](../compose-material3/material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only Icon · material3 has an image that can show an image or media. |
| [Icon · spark-core](../rhodist-pilot-spark-android/spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only Icon · spark-core has an image that can show an image or media. |
| [Illustration](../rhodist-pilot-spark-android/spark-illustration.md) | spark | Jetpack Compose | 86.0 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only Illustration has an image that can show an image or media. |
| [IllustrationContent](../rhodist-pilot-spark-android/spark-catalog-samples-bottomsheet-bottomsheetconfigurator-817a6f5b-illustrationcontent.md) | spark-catalog | Jetpack Compose | 50.1 | Both are images. Both have an image that can carry a label. | Only this one has text in an image. Only IllustrationContent has an image that can show an image or media. |
