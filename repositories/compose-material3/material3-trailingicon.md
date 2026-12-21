---
name: TrailingIcon
repository: compose/material3
source: commonMain/androidx/compose/material3/ExposedDropdownMenu.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 73.57
findings:
  - component description
  - composed content
  - few runtime dependencies
  - few todos
  - image name
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TrailingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TrailingIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["TrailingIcon"]{0.0000, 1.0000, 1.0000, 0.5714, 0.5477, 0.7500, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **File size.** The component is 1208 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 14. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title TrailingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TrailingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Image: [0.62, 0.56]
    AvatarImage · radix-ui/react-avatar: [0.59, 0.60]
    RatingStarView: [0.59, 0.55]
    AvatarImage · bits-ui: [0.56, 0.37]
    ActiveIcon: [0.52, 0.39]
    AppIcon: [0.52, 0.09]
    Icon · material3: [0.52, 0.78]
    Icon · spark-core: [0.52, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Image](../compose-foundation/foundation-image.md) | foundation | Jetpack Compose | 77.3 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only AvatarImage · @radix-ui/react-avatar can appear only sometimes. |
| [RatingStarView](../rhodist-pilot-spark-ios/sparkcomponentrating-ratingstarview.md) | SparkComponentRating | SwiftUI | 76.5 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only RatingStarView can appear only sometimes. |
| [AvatarImage · bits-ui](../rhodist-pilot-bits-ui/bits-ui-avatarimage.md) | bits-ui | Svelte | 65.7 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only AvatarImage · bits-ui can appear only sometimes, and has room for content. |
| [ActiveIcon](material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only ActiveIcon has an image that can carry a label. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only AppIcon has an image that can carry a label. |
| [Icon · material3](material3-commonmain-androidx-compose-material3-icon-icon.md) | material3 | Jetpack Compose | 90.1 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only Icon · material3 has an image that can carry a label. |
| [Icon · spark-core](../rhodist-pilot-spark-android/spark-core-icon.md) | spark-core | Jetpack Compose | 72.3 | Both are images. Both have an image that can show an image or media. | Only this one can appear elsewhere on the page. Only Icon · spark-core has an image that can carry a label. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
