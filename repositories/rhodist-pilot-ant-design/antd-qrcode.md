---
name: QRCode
repository: rhodist-pilot/ant-design
source: components/qr-code/index.tsx
framework: React
written or installed: written
owner: none
score: 83.37
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# QRCode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QRCode
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["QRCode"]{1.0000, 0.5556, 0.7500, 0.8769, 0.5000, 0.9625, 1.0000, 0.5500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 152.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 514.8 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 23.3 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: statusRender (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className, rootClassName, prefixCls, onRefresh, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["QRCodeCanvas"] --> c["QRCode"]
  p1["QRcodeStatus"] --> c
  p2["QRCodeSVG"] --> c
```

## Similarity

```mermaid
quadrantChart
    title QRCode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QRCode: [0.93, 0.50] radius: 8, color: #1a7f37
    QRCodeCanvas: [0.48, 0.33]
    WaAvatar: [0.47, 0.39]
    FileUpload.PreviewImage: [0.46, 0.48]
    NzQrcodeCanvas: [0.45, 0.04]
    NzAvatar: [0.41, 0.32]
    NzListItemMetaAvatar: [0.41, 0.25]
    NzQRCode: [0.41, 0.44]
    Avatar.Image: [0.40, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both have an image that can load something, show an image or media, carry a label and show content. | Only this one can go somewhere, and has an image that can draw a picture. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both have an image that can load something, show an image or media, carry a label and show content. | Only this one can go somewhere, and has an image that can draw a picture. Only WaAvatar has room for content. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Not found in this one: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Only NzAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Only NzListItemMetaAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzQRCode](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) | ng-zorro-antd | Angular | 80.0 | Both can go somewhere, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only NzQRCode has a button that can be pressed, has text that can show content, and has text in a button. Not found in either: what it is for. |
| [Avatar.Image](../rhodist-pilot-spark-web/spark-ui-components-avatar-image.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Only Avatar.Image has an image that can be hidden. Not found in this one: what it is for. Not found in Avatar.Image: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
