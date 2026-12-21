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
rhodist version: source-42e1f44fabbe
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 222.5 KB of code from outside its repository, most of it from @ant-design/cssinjs, @rc-component/util, @rc-component/motion. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 51511 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, classNames, styles, items, itemRender, fresh. _Effort: small._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: itemRender (slot). _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Masonry.tsx:210`: React Hook useEffect has a missing dependency: 'collectItemSize'
  - `Masonry.tsx:217`: React Hook useLayoutEffect has a missing dependency: 'onLayoutChange'
  - `Masonry.tsx:229`: React Hook useLayoutEffect has missing dependencies: 'onLayoutChange', 'items', and 'items.length'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
    QRCodeCanvas: [0.18, 0.47]
    WaAvatar: [0.18, 0.54]
    Avatar · antd: [0.17, 0.59]
    Avatar.Group: [0.17, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) | @base-ui/react | React | 80.4 | Both can load something and appear only sometimes. | Only this one can show content. Only AvatarImage has an image that can be hidden. Not found in this one: what it is for. |
| [Avatar · naive-ui](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both can load something, appear only sometimes and show content. | Only Avatar · naive-ui has an image that can show an image or media, has text that can show content, and has an image in text. Not found in this one: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can load something, appear only sometimes and show content. | Only FileUpload.PreviewImage has an image that can show an image or media and carry a label. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can load something and appear only sometimes. | Only this one can show content. Only NzQrcodeCanvas has an image that can show an image or media and carry a label. Not found in this one: what it is for. |
| [QRCodeCanvas](../react-component-qrcode/rc-component-qrcode-qrcodecanvas.md) | @rc-component/qrcode | React | 72.3 | Both can load something, appear only sometimes and show content. | Only QRCodeCanvas has an image that can show an image or media, carry a label and show content. Not found in either: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can load something, appear only sometimes and show content. | Only WaAvatar has an image that can show an image or media, carry a label and show content. Not found in this one: what it is for. |
| [Avatar · antd](antd-avatar.md) | antd | React | 79.5 | Both can load something, appear only sometimes and show content. | Only Avatar · antd has an image that can show an image or media and carry a label, and has text that can show content. Not found in this one: what it is for. |
| [Avatar.Group](antd-avatar-group.md) | antd | React | 73.0 | Both can load something, appear only sometimes and show content. | Only Avatar.Group has an image that can show an image or media and carry a label, and has text that can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
