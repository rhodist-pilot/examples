---
name: QRCodeCanvas
repository: react-component/qrcode
source: es/QRCodeCanvas.js
framework: React
written or installed: installed
owner: none
score: 72.28
findings:
  - component description
  - composed content
  - few inputs
  - import hygiene
  - input documentation
  - required input defaults
  - semantic elements
  - simple functions
  - tree shakability
  - typed inputs
very similar components: none
component version: 2.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# QRCodeCanvas

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QRCodeCanvas
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["QRCodeCanvas"]{0.7692, 1.0000, 0.5800, 0.0000, 0.6667, 0.8292, 1.0000, 0.7333, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, size, level, bgColor, fgColor, includeMargin, minVersion, marginSize, style, imageSettings, boostLevel. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: value, size, level, bgColor, fgColor, includeMargin, minVersion, marginSize, style, imageSettings, boostLevel. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 41590 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5786 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.8 KB of code from outside its repository, most of it from @babel/runtime. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'value', 'marginSize', 'style', 'boostLevel', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["QRCodeCanvas"] --> u0["QRCode"]
```

**Components built on QRCodeCanvas**

- [QRCode](../rhodist-pilot-ant-design/antd-qrcode.md)

## Similarity

```mermaid
quadrantChart
    title QRCodeCanvas
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QRCodeCanvas: [0.93, 0.50] radius: 8, color: #1a7f37
    WaAvatar: [0.65, 0.57]
    FileUpload.PreviewImage: [0.64, 0.67]
    NzQrcodeCanvas: [0.64, 0.23]
    NzAvatar: [0.54, 0.51]
    NzListItemMetaAvatar: [0.54, 0.43]
    Avatar: [0.51, 0.62]
    Avatar.Group: [0.51, 0.51]
    Avatar.Image: [0.50, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both have an image that can load something, show an image or media, carry a label and show content. | Only WaAvatar has room for content. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Not found in this one: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only NzAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only NzListItemMetaAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only Avatar has text that can show content, and has an image in text. Not found in this one: what it is for. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only Avatar.Group has text that can show content, and has an image in text. Not found in either: what it is for. |
| [Avatar.Image](../rhodist-pilot-spark-web/spark-ui-components-avatar-image.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only Avatar.Image has an image that can be hidden. Not found in this one: what it is for. Not found in Avatar.Image: what it is for and what it is made of. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
