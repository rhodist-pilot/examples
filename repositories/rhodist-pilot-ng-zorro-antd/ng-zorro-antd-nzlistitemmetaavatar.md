---
name: NzListItemMetaAvatar
repository: rhodist-pilot/ng-zorro-antd
source: components/list/list-item-meta-cell.ts
framework: Angular
written or installed: written
owner: "@cipchk"
score: 68.18
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzListItemMetaAvatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzListItemMetaAvatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzListItemMetaAvatar"]{1.0000, 0.8000, 0.0000, 0.4400, 0.5952, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSrc. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 57001 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10333 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["nz-avatar"] --> c["NzListItemMetaAvatar"]
  c --> u0["NzListItemMeta"]
```

**Components built on NzListItemMetaAvatar**

- [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md)

## Similarity

```mermaid
quadrantChart
    title NzListItemMetaAvatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzListItemMetaAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzAvatar: [0.72, 0.58]
    Avatar.Group: [0.64, 0.58]
    Avatar: [0.63, 0.69]
    WaAvatar: [0.57, 0.64]
    FileUpload.PreviewImage: [0.56, 0.74]
    NzListItemMeta: [0.56, 0.52]
    NzQrcodeCanvas: [0.56, 0.30]
    QRCodeCanvas: [0.54, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzAvatar](ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Not found in either: what it is for. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image. Only Avatar.Group has an image in text and room for content in text. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has room for content and an image. Only Avatar has an image in text and room for content in text. Not found in this one: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content. Only WaAvatar has an image that can show content. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only NzListItemMeta has a heading that can show content, and has room for content in a heading. Not found in either: what it is for. |
| [NzQrcodeCanvas](ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has room for content. Only QRCodeCanvas has an image that can show content. Not found in either: what it is for. |
