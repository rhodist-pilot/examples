---
name: DefaultRenderEmpty
repository: rhodist-pilot/ant-design
source: components/config-provider/defaultRenderEmpty.tsx
framework: React
written or installed: written
owner: none
score: 72.68
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DefaultRenderEmpty

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DefaultRenderEmpty
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DefaultRenderEmpty"]{1.0000, 0.6000, 0.2143, 0.8800, 0.5000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: componentName. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 73.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 308.5 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 12.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Empty"] --> c["DefaultRenderEmpty"]
  c --> u0["List"]
```

**Components built on DefaultRenderEmpty**

- [List](antd-list.md)

## Similarity

```mermaid
quadrantChart
    title DefaultRenderEmpty
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DefaultRenderEmpty: [0.93, 0.50] radius: 8, color: #1a7f37
    Empty: [0.67, 0.63]
    SparkAvatarCompany: [0.67, 0.65]
    CatalogTabBar: [0.62, 0.13]
    SnackBarContent: [0.62, 0.61]
    AccordionDemoHorizontalCards: [0.61, 0.27]
    RatingStar: [0.61, 0.71]
    RatingStarSample: [0.61, 0.31]
    EmptyExamplesState: [0.58, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Empty](antd-components-empty-index-empty.md) | antd | React | 80.5 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have room for content. | Not found in either: what it is for. |
| [SparkAvatarCompany](../rhodist-pilot-spark-android/spark-sparkavatarcompany.md) | spark | Jetpack Compose | 81.4 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have room for content. | Not found in either: what it is for. |
| [CatalogTabBar](../rhodist-pilot-spark-android/spark-catalog-catalogtabbar.md) | spark-catalog | Jetpack Compose | 50.6 | Both have an image that can show an image or media and carry a label, and have room for content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SnackBarContent](../rhodist-pilot-spark-android/spark-snackbarcontent.md) | spark | Jetpack Compose | 79.5 | Both have an image that can show an image or media and carry a label, and have room for content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [AccordionDemoHorizontalCards](../rhodist-pilot-bits-ui/docs-accordiondemohorizontalcards.md) | docs | Svelte | 59.1 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has room for content. Not found in either: what it is for. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Not found in this one: what it is for. |
| [RatingStarSample](../rhodist-pilot-spark-android/spark-catalog-ratingstarsample.md) | spark-catalog | Jetpack Compose | 61.3 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [EmptyExamplesState](../rhodist-pilot-spark-android/spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Only EmptyExamplesState has text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
