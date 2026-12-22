---
name: NzAvatar
repository: rhodist-pilot/ng-zorro-antd
source: components/avatar/avatar.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 72.73
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - loading state handling
  - null tolerance
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzAvatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzAvatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzAvatar"]{1.0000, 1.0000, 0.8197, 0.0000, 0.3385, 0.5952, 0.9167, 1.0000, 1.0000, 0.1364, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShape, nzSize, nzGap, nzText, nzSrc, nzSrcSet, nzAlt, nzIcon, nzLoading, nzFetchPriority, onNzError. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 53413 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: nzGap. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the 7 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzAvatar"] --> u0["NzListItemMetaAvatar"]
```

**Components built on NzAvatar**

- [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md)

## Similarity

```mermaid
quadrantChart
    title NzAvatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemMetaAvatar: [0.72, 0.42]
    Avatar.Group: [0.64, 0.50]
    Avatar: [0.63, 0.61]
    WaAvatar: [0.57, 0.56]
    FileUpload.PreviewImage: [0.56, 0.66]
    NzListItemMeta: [0.56, 0.45]
    NzQrcodeCanvas: [0.56, 0.22]
    QRCodeCanvas: [0.54, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Not found in either: what it is for. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image. Only Avatar.Group has an image in text and room for content in text. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has room for content and an image. Only Avatar has an image in text and room for content in text. Not found in this one: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content. Only WaAvatar has an image that can show content. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has room for content. Not found in either: what it is for. |
| [NzListItemMeta](ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only NzListItemMeta has a heading that can show content, and has room for content in a heading. Not found in either: what it is for. |
| [NzQrcodeCanvas](ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has room for content. Not found in this one: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has room for content. Only QRCodeCanvas has an image that can show content. Not found in either: what it is for. |
