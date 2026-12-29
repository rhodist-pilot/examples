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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzShape, nzSize, nzGap, nzText, nzSrc, nzSrcSet, nzAlt, nzIcon, nzLoading, nzFetchPriority, onNzError. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 53.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzGap. Add a type to each one. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Code Quality

- **Import structure.** The code has 7 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
