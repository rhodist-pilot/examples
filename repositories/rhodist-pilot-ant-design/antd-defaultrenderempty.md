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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: componentName. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 73584 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 308.5 KB of code from outside its repository, most of it from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 12804 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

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
