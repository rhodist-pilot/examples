---
name: Avatar.Image
repository: rhodist-pilot/spark-web
source: packages/components/src/avatar/AvatarImage.tsx
framework: React
written or installed: written
owner: none
score: 81.38
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - input defaults
  - input documentation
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

# Avatar.Image

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar.Image
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar.Image"]{1.0000, 1.0000, 0.6667, 0.5625, 0.8000, 0.1667, 1.0000, 0.8819, 0.8000, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 8.5 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-compose-refs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: asChild, className, src, onLoad, onError. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Avatar.Image"] --> u0["A11yAvatar"]
```

**Components built on Avatar.Image**

- [A11yAvatar](spark-a11yavatar.md)

## Similarity

```mermaid
quadrantChart
    title Avatar.Image
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar.Image: [0.93, 0.50] radius: 8, color: #1a7f37
    NzQrcodeCanvas: [0.53, 0.08]
    FileUpload.PreviewImage: [0.52, 0.52]
    QRCodeCanvas: [0.50, 0.36]
    WaAvatar: [0.50, 0.42]
    Avatar: [0.49, 0.47]
    Avatar.Group: [0.49, 0.36]
    NzAvatar: [0.49, 0.36]
    NzListItemMetaAvatar: [0.49, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [FileUpload.PreviewImage](spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only FileUpload.PreviewImage can show content. Not found in this one: what it is for and what it is made of. Not found in FileUpload.PreviewImage: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only QRCodeCanvas has an image that can show content. Not found in this one: what it is for and what it is made of. Not found in QRCodeCanvas: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only WaAvatar has an image that can show content. Not found in this one: what it is for and what it is made of. |
| [Avatar](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only Avatar has text that can show content. Not found in this one: what it is for and what it is made of. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only Avatar.Group has text that can show content. Not found in this one: what it is for and what it is made of. Not found in Avatar.Group: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only NzAvatar has text that can show content. Not found in this one: what it is for and what it is made of. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can be hidden. Only NzListItemMetaAvatar has text that can show content. Not found in this one: what it is for and what it is made of. Not found in NzListItemMetaAvatar: what it is for. |
