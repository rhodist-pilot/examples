---
name: NextScript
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
rhodist version: source-104857db1256
---

# NextScript

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NextScript
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["NextScript"]{1.0000, 0.2000, 0.0000, 0.4524, 0.5936, 1.0000, 0.2632, 1.0000, 1.0000}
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
  c["NextScript"] --> u0["Document"]
```

**Components built on NextScript**

- [Document](next-document.md)

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 53.1 |

## Similarity

```mermaid
quadrantChart
    title NextScript
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NextScript: [0.93, 0.50] radius: 8, color: #1a7f37
    RatingStarsUIStackView: [0.44, 0.73]
    AvatarImage · bits-ui: [0.36, 0.61]
    AvatarImage · radix-ui/react-avatar: [0.36, 0.84]
    RatingStarView: [0.36, 0.79]
    ButtonUIImageView: [0.34, 0.83]
    IconUIView: [0.34, 0.68]
    RatingStarUIView: [0.34, 0.92]
    SparkUIIcon: [0.34, 0.93]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RatingStarsUIStackView](../rhodist-pilot-spark-ios/spark-ratingstarsuistackview.md) | Spark | UIKit | 73.2 | Both can show an image or media and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. Not found in RatingStarsUIStackView: what it is for and what it is made of. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both can show an image or media and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both can show an image or media and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [RatingStarView](../rhodist-pilot-spark-ios/sparkcomponentrating-ratingstarview.md) | SparkComponentRating | SwiftUI | 76.5 | Both can show an image or media and appear only sometimes. | Only this one can show content. Not found in this one: what it is for. |
| [ButtonUIImageView](../rhodist-pilot-spark-ios/spark-buttonuiimageview.md) | Spark | UIKit | 78.9 | Both can show an image or media. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in ButtonUIImageView: what it is for and what it is made of. |
| [IconUIView](../rhodist-pilot-spark-ios/spark-iconuiview.md) | Spark | UIKit | 69.8 | Both can show an image or media. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in IconUIView: what it is for and what it is made of. |
| [RatingStarUIView](../rhodist-pilot-spark-ios/spark-ratingstaruiview.md) | Spark | UIKit | 84.7 | Both can show an image or media. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in RatingStarUIView: what it is for and what it is made of. |
| [SparkUIIcon](../rhodist-pilot-spark-ios/spark-sparkuiicon.md) | Spark | UIKit | 85.2 | Both can show an image or media. | Only this one can appear only sometimes and show content. Not found in this one: what it is for. Not found in SparkUIIcon: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
