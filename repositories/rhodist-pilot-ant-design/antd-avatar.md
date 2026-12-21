---
name: Avatar
repository: rhodist-pilot/ant-design
source: components/avatar/Avatar.tsx
framework: React
written or installed: written
owner: none
score: 79.5
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - simple functions
  - usage guidance
  - validated urls
very similar components:
  - Avatar · naive-ui
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Avatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Avatar"]{1.0000, 1.0000, 0.6639, 0.6563, 0.6154, 0.5000, 0.7500, 1.0000, 1.0000, 0.1875, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 13 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 194.0 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @ant-design/cssinjs-utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 49303 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: gap, draggable, style, prefixCls, className, rootClassName, children, alt, crossOrigin, onClick. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input naming.** Rename inputs to follow the org's conventions: src (slot), icon (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 30. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ResizeObserver"] --> c["Avatar"]
  c --> u0["Avatar.Group"]
```

**Components built on Avatar**

- [Avatar.Group](antd-avatar-group.md)

## Similarity

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar · naive-ui: [0.78, 0.18]
    Avatar.Group: [0.71, 0.39]
    NzAvatar: [0.63, 0.39]
    NzListItemMetaAvatar: [0.63, 0.31]
    FileUpload.PreviewImage: [0.54, 0.55]
    NzQrcodeCanvas: [0.53, 0.11]
    NzListItemMeta: [0.53, 0.34]
    QRCodeCanvas: [0.51, 0.38]
```

The most similar is Avatar · naive-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar · naive-ui](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both are text. Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only this one has an image that can carry a label. |
| [Avatar.Group](antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only Avatar.Group has room for content. Not found in Avatar.Group: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzAvatar has room for content and an image. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzListItemMetaAvatar has room for content and an image. Not found in NzListItemMetaAvatar: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has an image in text. Only FileUpload.PreviewImage has an image. Not found in FileUpload.PreviewImage: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | This one is text and NzQrcodeCanvas is an image. Only this one has text that can show content, and has an image in text. |
| [NzListItemMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzListItemMeta has a heading that can show content, and has room for content in a heading. Not found in NzListItemMeta: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 72.3 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has an image in text. Only QRCodeCanvas has an image that can show content. Not found in QRCodeCanvas: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
