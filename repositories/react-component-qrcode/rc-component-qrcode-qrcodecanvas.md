---
name: QRCodeCanvas
repository: react-component/qrcode
source: es/QRCodeCanvas.js
framework: React
written or installed: installed
owner: none
score: 73.24
findings:
  - component description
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
rhodist version: source-104857db1256
---

# QRCodeCanvas

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QRCodeCanvas
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["QRCodeCanvas"]{0.7692, 1.0000, 0.5800, 0.0000, 0.6667, 0.8292, 1.0000, 0.7333, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, size, level, bgColor, fgColor, includeMargin, minVersion, marginSize, style, imageSettings, boostLevel. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: value, size, level, bgColor, fgColor, includeMargin, minVersion, marginSize, style, imageSettings, boostLevel. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 41.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 5.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 1.8 KB of code from outside its repository, mostly from @babel/runtime. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: value, marginSize, style, boostLevel. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
    WaAvatar: [0.65, 0.55]
    FileUpload.PreviewImage: [0.64, 0.65]
    NzQrcodeCanvas: [0.64, 0.21]
    NzAvatar: [0.54, 0.49]
    NzListItemMetaAvatar: [0.54, 0.42]
    Avatar: [0.51, 0.60]
    Avatar.Group: [0.51, 0.50]
    Avatar.Image: [0.50, 0.64]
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
