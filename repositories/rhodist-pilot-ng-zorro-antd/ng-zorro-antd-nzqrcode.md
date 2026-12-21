---
name: NzQRCode
repository: rhodist-pilot/ng-zorro-antd
source: components/qr-code/qrcode.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 79.95
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzQRCode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzQRCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzQRCode"]{1.0000, 1.0000, 0.9429, 0.0000, 0.5385, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzType, nzColor, nzBgColor, nzSize, nzIcon, nzIconSize, nzBordered, nzStatus, nzLevel, nzStatusRender, nzBoostLevel, nzPadding, onNzRefresh. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 185469 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 28596 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["nz-qrcode-canvas"] --> c["NzQRCode"]
  p1["nz-qrcode-svg"] --> c
  p2["nz-spin"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NzQRCode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzQRCode: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAvatar: [0.44, 0.38]
    NzListItemMetaAvatar: [0.44, 0.30]
    Avatar.Group: [0.44, 0.38]
    Avatar: [0.43, 0.49]
    QRCode: [0.41, 0.56]
    NzListItemMeta: [0.39, 0.33]
    FileUpload.PreviewImage: [0.37, 0.54]
    WaAvatar: [0.37, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAvatar](ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one can go somewhere, has a button that can be pressed, and has an image that can draw a picture. Not found in either: what it is for. |
| [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one can go somewhere, has a button that can be pressed, and has an image that can draw a picture. Not found in either: what it is for. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one can go somewhere, has a button that can be pressed, and has an image that can draw a picture. Only Avatar.Group has an image in text and room for content in text. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one can go somewhere, has a button that can be pressed, and has an image that can draw a picture. Only Avatar has an image in text and room for content in text. Not found in this one: what it is for. |
| [QRCode](../rhodist-pilot-ant-design/antd-qrcode.md) | antd | React | 83.4 | Both can go somewhere, and have an image that can load something, show an image or media and carry a label. | Only this one has a button that can be pressed, has text that can show content, and has text in a button. Only QRCode has an image that can show content. Not found in either: what it is for. |
| [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one can go somewhere, has a button that can be pressed, and has an image that can draw a picture. Only NzListItemMeta has a heading that can show content, and has room for content in a heading. Not found in either: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, has a button that can be pressed, and has text that can show content. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one can go somewhere, has a button that can be pressed, and has text that can show content. Only WaAvatar has an image that can show content. Not found in this one: what it is for. |
