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
rhodist version: source-253f0ffe9790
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

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: onLoad, onLoadingComplete. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: onLoad, onLoadingComplete. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 98.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onLoad, onLoadingComplete. Add a type to each one. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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
    QRCodeCanvas: [0.37, 0.65]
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
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only QRCodeCanvas has an image that can carry a label and show content. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only WaAvatar has an image that can carry a label and show content. Not found in this one: what it is for. |
| [QRCode](../rhodist-pilot-ant-design/antd-qrcode.md) | antd | React | 83.4 | Both can go somewhere and appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form. Only QRCode has an image that can carry a label, show content and draw a picture. Not found in either: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only NzAvatar has text that can show content, and has an image that can carry a label. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere. Only NzListItemMetaAvatar has text that can show content, and has an image that can carry a label. Not found in either: what it is for. |
| [Avatar](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one can work in a form and go somewhere, and has an image. Only Avatar has text that can show content, and has an image in text. Not found in this one: what it is for. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
