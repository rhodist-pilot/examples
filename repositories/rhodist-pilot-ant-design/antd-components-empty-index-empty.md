---
name: Empty
repository: rhodist-pilot/ant-design
source: components/empty/index.tsx
framework: React
written or installed: written
owner: none
score: 80.47
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - validated urls
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Empty

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Empty
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Empty"]{1.0000, 1.0000, 0.7222, 0.6875, 0.5400, 0.5000, 1.0000, 1.0000, 1.0000, 0.1000, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 54458 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 175.9 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 9631 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, imageStyle, image, description, children, classNames, styles. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: image (slot), description (slot). _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Empty"] --> u0["DefaultRenderEmpty"]
```

**Components built on Empty**

- [DefaultRenderEmpty](antd-defaultrenderempty.md)

## Similarity

```mermaid
quadrantChart
    title Empty
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Empty: [0.93, 0.50] radius: 8, color: #1a7f37
    DefaultRenderEmpty: [0.67, 0.37]
    SparkAvatarCompany: [0.67, 0.52]
    CatalogTabBar: [0.62, 0.03]
    SnackBarContent: [0.62, 0.48]
    AccordionDemoHorizontalCards: [0.61, 0.14]
    RatingStar: [0.61, 0.58]
    RatingStarSample: [0.61, 0.18]
    EmptyExamplesState: [0.58, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DefaultRenderEmpty](antd-defaultrenderempty.md) | antd | React | 72.7 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have room for content. | Not found in either: what it is for. |
| [SparkAvatarCompany](../rhodist-pilot-spark-android/spark-sparkavatarcompany.md) | spark | Jetpack Compose | 81.4 | Both can appear only sometimes, have an image that can show an image or media and carry a label, and have room for content. | Not found in either: what it is for. |
| [CatalogTabBar](../rhodist-pilot-spark-android/spark-catalog-catalogtabbar.md) | spark-catalog | Jetpack Compose | 50.6 | Both have an image that can show an image or media and carry a label, and have room for content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [SnackBarContent](../rhodist-pilot-spark-android/spark-snackbarcontent.md) | spark | Jetpack Compose | 79.5 | Both have an image that can show an image or media and carry a label, and have room for content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [AccordionDemoHorizontalCards](../rhodist-pilot-bits-ui/docs-accordiondemohorizontalcards.md) | docs | Svelte | 59.1 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has room for content. Not found in either: what it is for. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Not found in this one: what it is for. |
| [RatingStarSample](../rhodist-pilot-spark-android/spark-catalog-ratingstarsample.md) | spark-catalog | Jetpack Compose | 61.3 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Not found in either: what it is for. |
| [EmptyExamplesState](../rhodist-pilot-spark-android/spark-catalog-emptyexamplesstate.md) | spark-catalog | Jetpack Compose | 67.6 | Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one can show content, and has room for content. Only EmptyExamplesState has text. Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
