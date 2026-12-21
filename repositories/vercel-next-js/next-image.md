---
name: Image
repository: vercel/next.js
source: dist/esm/client/image-component.js
framework: React
written or installed: installed
owner: none
score: 64.44
findings:
  - component description
  - composed content
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - required input defaults
  - simple functions
  - ssr compatibility
  - style overrides
  - tree shakability
  - typed inputs
very similar components: none
component version: 16.2.11
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Image

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Image
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Image"]{1.0000, 1.0000, 0.6000, 0.0000, 0.4524, 0.7417, 1.0000, 0.0000, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: onLoad, onLoadingComplete. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'onLoad', 'onLoadingComplete', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 98012 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: onLoad, onLoadingComplete. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Head"] --> c["Image"]
  p1["ImageElement"] --> c
  p2["ImagePreload"] --> c
```

### Other versions in this audit

The organization also uses these versions of this component. Each is scored separately.

| Version | Where | Score |
| :--- | :--- | ---: |
| 16.2.2 | installed from vercel/next.js | 59.3 |

## Similarity

```mermaid
quadrantChart
    title Image
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Image: [0.93, 0.50] radius: 8, color: #1a7f37
    FileUpload.PreviewImage: [0.38, 0.80]
    NzQrcodeCanvas: [0.38, 0.36]
    QRCodeCanvas: [0.37, 0.63]
    WaAvatar: [0.37, 0.70]
    QRCode: [0.37, 0.82]
    NzAvatar: [0.36, 0.64]
    NzListItemMetaAvatar: [0.36, 0.56]
    Avatar: [0.36, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only FileUpload.PreviewImage has an image that can carry a label. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form, go somewhere and show content. Only NzQrcodeCanvas has an image that can carry a label. Not found in this one: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 72.3 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only QRCodeCanvas has an image that can carry a label and show content. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only WaAvatar has an image that can carry a label and show content. Not found in this one: what it is for. |
| [QRCode](../rhodist-pilot-ant-design/antd-qrcode.md) | antd | React | 83.4 | Both can go somewhere and appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form. Only QRCode has an image that can carry a label, show content and draw a picture. Not found in either: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only NzAvatar has text that can show content, and has an image that can carry a label. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only NzListItemMetaAvatar has text that can show content, and has an image that can carry a label. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere, and has an image. Only Avatar has text that can show content, and has an image in text. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
