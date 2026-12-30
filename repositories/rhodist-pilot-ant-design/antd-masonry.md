---
name: Masonry
repository: rhodist-pilot/ant-design
source: components/masonry/Masonry.tsx
framework: React
written or installed: written
owner: none
score: 74.1
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
  - visual regression baseline
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Masonry

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Masonry
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Masonry"]{1.0000, 0.7333, 0.7292, 0.5692, 0.5000, 0.9000, 1.0000, 0.0000, 0.1667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Could not be checked: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 222.5 KB of code from outside its repository, mostly from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 51.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: itemRender (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Masonry.tsx:210`: React Hook useEffect has a missing dependency: 'collectItemSize'
  - `Masonry.tsx:217`: React Hook useLayoutEffect has a missing dependency: 'onLayoutChange'
  - `Masonry.tsx:229`: React Hook useLayoutEffect has missing dependencies: 'onLayoutChange', 'items', and 'items.length'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotionList"] --> c["Masonry"]
  p1["MasonryItem"] --> c
  p2["ResizeObserver"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Masonry
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Masonry: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarImage: [0.22, 0.61]
    Avatar · naive-ui: [0.21, 0.27]
    FileUpload.PreviewImage: [0.19, 0.64]
    NzQrcodeCanvas: [0.19, 0.20]
    QRCodeCanvas: [0.18, 0.49]
    WaAvatar: [0.18, 0.54]
    Avatar · antd: [0.17, 0.59]
    Avatar.Group: [0.17, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) | @base-ui/react | React | 80.4 | Both can load something and appear only sometimes. | Only this one can show content. Only AvatarImage has an image that can be hidden. Not found in this one: what it is for. |
| [Avatar · naive-ui](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both can load something, appear only sometimes and show content. | Only Avatar · naive-ui has an image that can show an image or media, has text that can show content, and has an image in text. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can load something, appear only sometimes and show content. | Only FileUpload.PreviewImage has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can load something and appear only sometimes. | Only this one can show content. Only NzQrcodeCanvas has an image that can show an image or media and carry a label. Not found in this one: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 73.2 | Both can load something, appear only sometimes and show content. | Only QRCodeCanvas has an image that can show an image or media, carry a label and show content. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can load something, appear only sometimes and show content. | Only WaAvatar has an image that can show an image or media, carry a label and show content. Not found in this one: what it is for. |
| [Avatar · antd](antd-avatar.md) | antd | React | 79.5 | Both can load something, appear only sometimes and show content. | Only Avatar · antd has an image that can show an image or media and carry a label, and has text that can show content. Not found in this one: what it is for. |
| [Avatar.Group](antd-avatar-group.md) | antd | React | 73.9 | Both can load something, appear only sometimes and show content. | Only Avatar.Group has an image that can show an image or media and carry a label, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
