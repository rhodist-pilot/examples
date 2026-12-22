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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, crossOrigin, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, scriptLoader, crossOrigin, nextScriptWorkers, strategy, src, children, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, crossOrigin, strategy, crossOrigin, nonce, strategy, children, dangerouslySetInnerHTML, src, key, value. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 38 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: assetPrefix, buildManifest, assetQueryString, disableOptimizedLoading, crossOrigin, dynamicImports, assetPrefix, isDevelopment, assetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, buildManifest, isDevelopment, assetQueryString, mutableAssetQueryString, disableOptimizedLoading, crossOrigin, assetPrefix, scriptLoader, crossOrigin, nextScriptWorkers, strategy, src, children, dangerouslySetInnerHTML, scriptLoader, disableOptimizedLoading, crossOrigin, strategy, crossOrigin, nonce, strategy, children, dangerouslySetInnerHTML, src, key, value. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'assetPrefix', 'buildManifest', 'assetQueryString', 'disableOptimizedLoading', 'dynamicImports', 'assetPrefix', 'isDevelopment', 'assetQueryString', 'disableOptimizedLoading', 'assetPrefix', 'buildManifest', 'isDevelopment', 'assetQueryString', 'mutableAssetQueryString', 'disableOptimizedLoading', 'assetPrefix', 'scriptLoader', 'nextScriptWorkers', 'strategy', 'dangerouslySetInnerHTML', 'scriptLoader', 'disableOptimizedLoading', 'strategy', 'nonce', 'strategy', 'dangerouslySetInnerHTML', 'key', 'value', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 91619 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 13874 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 43. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 563 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
