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
rhodist version: source-253f0ffe9790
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: icon, margin, cells, numCells, calculatedImageSettings, size, color, bgColor. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 45.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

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
    QRCodeCanvas: [0.64, 0.79]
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
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only QRCodeCanvas has an image that can show content. Not found in QRCodeCanvas: what it is for. |
| [RatingStar](../rhodist-pilot-spark-android/spark-ratingstar.md) | spark | Jetpack Compose | 85.3 | Both are images. Both can appear only sometimes, and have an image that can show an image or media and carry a label. | Only this one has an image that can load something. |
| [NzAvatar](ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only NzAvatar has text that can show content, and has room for content. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only NzListItemMetaAvatar has text that can show content, and has room for content. Not found in NzListItemMetaAvatar: what it is for. |
| [ActiveIcon](../compose-material3/material3-activeicon.md) | material3 | Jetpack Compose | 67.0 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has an image that can load something. |
| [AppIcon](../rhodist-pilot-spark-android/spark-catalog-appicon.md) | spark-catalog | Jetpack Compose | 48.8 | Both are images. Both have an image that can show an image or media and carry a label. | Only this one can appear only sometimes, and has an image that can load something. |
