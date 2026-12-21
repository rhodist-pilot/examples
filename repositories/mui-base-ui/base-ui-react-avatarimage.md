---
name: AvatarImage
repository: mui/base-ui
source: avatar/image/AvatarImage.mjs
framework: React
written or installed: installed
author: MUI Team
score: 80.42
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AvatarImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarImage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["AvatarImage"]{1.0000, 1.0000, 0.8572, 0.3571, 0.8572, 0.7917, 1.0000, 0.1250, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: sizes, srcSet, src. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `AvatarImage.mjs:26`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `AvatarImage.mjs:30`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

## Similarity

```mermaid
quadrantChart
    title AvatarImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarImage · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    NzQrcodeCanvas: [0.47, 0.09]
    Avatar.Image: [0.45, 0.52]
    WaAvatar: [0.43, 0.44]
    FileUpload.PreviewImage: [0.32, 0.53]
    Icon: [0.31, 0.48]
    QRCodeCanvas: [0.31, 0.36]
    AvatarImage · radix-ui/react-avatar: [0.27, 0.49]
    RatingStarView: [0.27, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both are images. Both can appear only sometimes, and have an image that can load something. | Only this one has an image that can be hidden. Only NzQrcodeCanvas has an image that can show an image or media and carry a label. |
| [Avatar.Image](../rhodist-pilot-spark-web/spark-ui-components-avatar-image.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, and have an image that can be hidden and load something. | Only Avatar.Image has an image that can show an image or media and carry a label. Not found in Avatar.Image: what it is for and what it is made of. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both are images. Both can appear only sometimes, and have an image that can load something. | Only this one has an image that can be hidden. Only WaAvatar has an image that can show an image or media, carry a label and show content. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something. | Only this one has an image that can be hidden. Only FileUpload.PreviewImage can show content, and has an image that can show an image or media and carry a label. Not found in FileUpload.PreviewImage: what it is for. |
| [Icon](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) | @ant-design/icons | React | 79.4 | Both are images. Both can be hidden and appear only sometimes, and have an image. | Only this one has an image that can be hidden and load something. Only Icon has an icon that can be hidden, and has an image that can take focus and be pressed. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 72.3 | Both can appear only sometimes, and have an image that can load something. | Only this one has an image that can be hidden. Only QRCodeCanvas has an image that can show an image or media, carry a label and show content. Not found in QRCodeCanvas: what it is for. |
| [AvatarImage · @radix-ui/react-avatar](../rhodist-pilot-primitives/radix-ui-react-avatar-avatarimage.md) | @radix-ui/react-avatar | React | 79.7 | Both are images. Both can appear only sometimes, and have an image. | Only this one has an image that can be hidden and load something. Only AvatarImage · @radix-ui/react-avatar has an image that can show an image or media. |
| [RatingStarView](../rhodist-pilot-spark-ios/sparkcomponentrating-ratingstarview.md) | SparkComponentRating | SwiftUI | 76.5 | Both are images. Both can appear only sometimes, and have an image. | Only this one has an image that can be hidden and load something. Only RatingStarView has an image that can show an image or media. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
