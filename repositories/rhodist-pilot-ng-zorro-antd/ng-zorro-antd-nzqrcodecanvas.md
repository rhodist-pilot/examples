---
name: NzQrcodeCanvas
repository: rhodist-pilot/ng-zorro-antd
source: components/qr-code/qrcode-canvas.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 56.07
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - image name
  - input documentation
  - semantic elements
  - ssr compatibility
  - state coverage
  - text overflow handling
  - theme compatibility
  - tree shakability
  - typography tokens
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components:
  - WaAvatar
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NzQrcodeCanvas

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzQrcodeCanvas
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzQrcodeCanvas"]{0.4615, 0.2743, 1.0000, 0.0000, 0.4000, 0.5952, 1.0000, 1.0000, 0.0000, 1.0000, 0.3750, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, margin, cells, numCells, calculatedImageSettings, size, color, bgColor. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 45915 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6473 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["NzQrcodeCanvas"] --> u0["NzQRCode"]
```

**Components built on NzQrcodeCanvas**

- [NzQRCode](ng-zorro-antd-nzqrcode.md)

## Similarity

```mermaid
quadrantChart
    title NzQrcodeCanvas
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzQrcodeCanvas: [0.93, 0.50] radius: 8, color: #1a7f37
    WaAvatar: [0.76, 0.84]
    FileUpload.PreviewImage: [0.67, 0.94]
    QRCodeCanvas: [0.64, 0.77]
    RatingStar: [0.57, 0.97]
    NzAvatar: [0.56, 0.78]
    NzListItemMetaAvatar: [0.56, 0.70]
    ActiveIcon: [0.54, 0.68]
    AppIcon: [0.54, 0.38]
```

The most similar is WaAvatar. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both are images. Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only WaAvatar has an image that can show content, and has room for content. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only FileUpload.PreviewImage can show content. Not found in FileUpload.PreviewImage: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 72.3 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only QRCodeCanvas has an image that can show content. Not found in QRCodeCanvas: what it is for. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has an image that can load something. |
| [NzAvatar](ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only NzAvatar has text that can show content, and has room for content. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only NzListItemMetaAvatar has text that can show content, and has room for content. Not found in NzListItemMetaAvatar: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has an image that can load something. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has an image that can load something. |
