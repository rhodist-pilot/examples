---
name: Document
repository: vercel/next.js
source: dist/esm/pages/_document.js
framework: React
written or installed: installed
owner: none
score: 59.3
findings:
  - component description
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - required input defaults
  - simple functions
  - small files
  - tree shakability
  - typed inputs
very similar components: none
component version: 16.2.11
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Document

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Document
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Document"]{1.0000, 0.2000, 0.0000, 0.4524, 0.5936, 1.0000, 0.2632, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, crossOrigin, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, scriptLoader, crossOrigin, nextScriptWorkers, strategy, src, children, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, crossOrigin, strategy, crossOrigin, nonce, strategy, children, dangerouslySetInnerHTML, src, key, value. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 38 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, crossOrigin, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, scriptLoader, crossOrigin, nextScriptWorkers, strategy, src, children, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, crossOrigin, strategy, crossOrigin, nonce, strategy, children, dangerouslySetInnerHTML, src, key, value. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, assetPrefix, scriptLoader, nextScriptWorkers, strategy, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, strategy, nonce, strategy, dangerouslySetInnerHTML, key, value. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 91.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 43 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 563 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Head"] --> c["Document"]
  p1["Html"] --> c
  p2["Main"] --> c
  p3["NextScript"] --> c
```

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 53.1 |

## Similarity

```mermaid
quadrantChart
    title Document
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Document: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarImage · bits-ui: [0.26, 0.61]
    Head: [0.26, 0.54]
    RatingStarsUIStackView: [0.26, 0.73]
    CollapseItemContent: [0.24, 0.67]
    DefaultRenderEmpty: [0.22, 0.72]
    Empty: [0.22, 0.85]
    SparkAvatarCompany: [0.22, 0.87]
    AvatarImage · radix-ui/react-avatar: [0.21, 0.84]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both can show an image or media and appear only sometimes, and have room for content. | Only this one can work in a form and show content. Not found in this one: what it is for. |
| [Head](next-head.md) | next | React | 61.5 | Both can work in a form, appear only sometimes and show content, and have room for content. | Only this one can show an image or media. Not found in either: what it is for. |
| [RatingStarsUIStackView](../rhodist-pilot-spark-ios/spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can show an image or media and appear only sometimes. | Only this one can work in a form and show content. Not found in this one: what it is for. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [CollapseItemContent](../rhodist-pilot-naive-ui/naive-ui-collapseitemcontent.md) | naive-ui | Vue | 69.5 | Both can work in a form, appear only sometimes and show content, and have room for content. | Only this one can show an image or media. Not found in either: what it is for. |
| [DefaultRenderEmpty](../rhodist-pilot-ant-design/antd-defaultrenderempty.md) | antd | React | 72.7 | Both can show an image or media, appear only sometimes and show content, and have room for content. | Only this one can work in a form. Only DefaultRenderEmpty has an image that can carry a label. Not found in either: what it is for. |
| [Empty](../rhodist-pilot-ant-design/antd-components-empty-index-empty.md) | antd | React | 80.5 | Both can show an image or media, appear only sometimes and show content, and have room for content. | Only this one can work in a form. Only Empty has an image that can carry a label. Not found in either: what it is for. |
| [SparkAvatarCompany](../rhodist-pilot-spark-android/spark-sparkavatarcompany.md) | spark | Jetpack Compose | 81.4 | Both can show an image or media, appear only sometimes and show content, and have room for content. | Only this one can work in a form. Only SparkAvatarCompany has an image that can carry a label. Not found in either: what it is for. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both can show an image or media and appear only sometimes. | Only this one can work in a form and show content, and has room for content. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
