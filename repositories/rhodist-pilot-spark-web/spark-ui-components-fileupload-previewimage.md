---
name: FileUpload.PreviewImage
repository: rhodist-pilot/spark-web
source: packages/components/src/file-upload/FileUploadPreviewImage.tsx
framework: React
written or installed: written
owner: none
score: 82.36
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - small dependency tree
  - tree shakability
  - validated urls
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# FileUpload.PreviewImage

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FileUpload.PreviewImage
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["FileUpload.PreviewImage"]{1.0000, 1.0000, 0.7500, 0.6875, 0.7800, 0.1667, 1.0000, 0.8819, 1.0000, 0.3333, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: fallback (slot). Rename them to match. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `FileUploadPreviewImage.tsx:33`: Calling setState synchronously within an effect can trigger cascading renders
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title FileUpload.PreviewImage
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FileUpload.PreviewImage: [0.93, 0.50] radius: 8, color: #1a7f37
    NzQrcodeCanvas: [0.67, 0.06]
    QRCodeCanvas: [0.64, 0.35]
    WaAvatar: [0.61, 0.40]
    NzAvatar: [0.56, 0.34]
    NzListItemMetaAvatar: [0.56, 0.26]
    Avatar: [0.54, 0.45]
    Avatar.Group: [0.54, 0.34]
    Avatar.Image: [0.52, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can show content. Not found in this one: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only QRCodeCanvas has an image that can show content. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only WaAvatar has an image that can show content, and has room for content. Not found in this one: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only NzAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only NzListItemMetaAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image. Only Avatar has text that can show content, and has an image in text. Not found in this one: what it is for. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image. Only Avatar.Group has text that can show content, and has an image in text. Not found in either: what it is for. |
| [Avatar.Image](spark-ui-components-avatar-image.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can show content. Only Avatar.Image has an image that can be hidden. Not found in this one: what it is for. Not found in Avatar.Image: what it is for and what it is made of. |
