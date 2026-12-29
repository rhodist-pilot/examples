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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzValue, nzType, nzColor, nzBgColor, nzSize, nzIcon, nzIconSize, nzBordered, nzStatus, nzLevel, nzStatusRender, nzBoostLevel, nzPadding, onNzRefresh. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 185.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### API Design

- **Input count.** The component takes 14 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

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
