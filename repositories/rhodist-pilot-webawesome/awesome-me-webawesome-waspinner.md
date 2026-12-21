---
name: WaSpinner
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/spinner/spinner.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 69.68
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - labels from page
  - no known vulnerabilities
  - semantic elements
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# WaSpinner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaSpinner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["WaSpinner"]{0.6000, 1.0000, 1.0000, 0.0000, 0.7000, 0.1667, 0.9167, 0.5000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 21096 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5566 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title WaSpinner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaSpinner: [0.93, 0.50] radius: 8, color: #1a7f37
    Spinner: [0.61, 0.76]
    WaProgressBar: [0.41, 0.58]
    ProgressRoot: [0.40, 0.82]
    Progress: [0.38, 0.68]
    CommandLoading: [0.37, 0.47]
    WaProgressRing: [0.32, 0.57]
    CircularProgressIndicator · material3: [0.29, 0.68]
    CircularProgressIndicator · spark: [0.29, 0.80]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Spinner](../vendor-ui-kit/vendor-ui-kit-spinner.md) | @vendor/ui-kit | React | 85.3 | Both are progress bars. Both have a progress bar that can carry a label. | Only Spinner has an icon that can be hidden and draw a picture. |
| [WaProgressBar](awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can carry a label. | Only WaProgressBar has a progress bar that can keep a value within limits and hold a value, and has room for content in a progress bar. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can carry a label. | Only ProgressRoot has a progress bar that can describe its value in words, show content and keep a value within limits. |
| [Progress](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can carry a label. | Only Progress has a progress bar that can describe its value in words, show content and keep a value within limits. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can carry a label. | Only CommandLoading has a progress bar that can show content, keep a value within limits and hold a value. |
| [WaProgressRing](awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can carry a label. | Only WaProgressRing has a progress bar that can carry a description, show content and keep a value within limits. |
| [CircularProgressIndicator · material3](../compose-material3/material3-circularprogressindicator.md) | material3 | Jetpack Compose | 80.4 | Both are progress bars. Both have a progress bar. | Only this one has a progress bar that can carry a label. |
| [CircularProgressIndicator · spark](../rhodist-pilot-spark-android/spark-circularprogressindicator.md) | spark | Jetpack Compose | 87.8 | Both are progress bars. Both have a progress bar. | Only this one has a progress bar that can carry a label. Only CircularProgressIndicator · spark can appear only sometimes, and has a progress bar that can hold a value. |
