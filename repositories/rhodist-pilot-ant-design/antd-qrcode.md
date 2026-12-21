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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 152510 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 514.8 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 23286 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: statusRender (slot). _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type, className, rootClassName, prefixCls, icon, iconSize, bordered, errorLevel, status, onRefresh, statusRender, classNames, styles, value, size, color, style, bgColor, marginSize, boostLevel. _Effort: small._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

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
    QRCodeCanvas: [0.48, 0.32]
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
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 72.3 | Both have an image that can load something, show an image or media, carry a label and show content. | Only this one can go somewhere, and has an image that can draw a picture. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both have an image that can load something, show an image or media, carry a label and show content. | Only this one can go somewhere, and has an image that can draw a picture. Only WaAvatar has room for content. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Not found in this one: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Only NzAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Only NzListItemMetaAvatar has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzQRCode](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcode.md) | ng-zorro-antd | Angular | 80.0 | Both can go somewhere, and have an image that can load something, show an image or media and carry a label. | Only this one has an image that can show content. Only NzQRCode has a button that can be pressed, has text that can show content, and has text in a button. Not found in either: what it is for. |
| [Avatar.Image](../rhodist-pilot-spark-web/spark-ui-components-avatar-image.md) | @spark-ui/components | React | 81.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, and has an image that can show content and draw a picture. Only Avatar.Image has an image that can be hidden. Not found in this one: what it is for. Not found in Avatar.Image: what it is for and what it is made of. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
