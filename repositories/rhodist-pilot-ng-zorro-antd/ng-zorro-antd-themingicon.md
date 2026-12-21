---
name: ThemingIcon
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/fixed-widgets/theming-icon.ts
framework: Angular
written or installed: written
owner: none
score: 69.26
findings:
  - component description
  - composed content
  - edge case coverage
  - image name
  - semantic elements
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ThemingIcon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ThemingIcon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["ThemingIcon"]{0.5625, 1.0000, 1.0000, 0.1000, 0.0000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  c["ThemingIcon"] --> u0["FixedWidgets"]
```

**Components built on ThemingIcon**

- [FixedWidgets](ng-zorro-antd-fixedwidgets.md)

## Similarity

```mermaid
quadrantChart
    title ThemingIcon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ThemingIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    Loading: [0.30, 0.59]
    Suffix: [0.22, 0.50]
    Icon: [0.21, 0.67]
    NzQrcodeSvg: [0.21, 0.27]
    QRCodeSVG: [0.21, 0.63]
    CellSignalNone: [0.20, 0.46]
    CellSignalNoneIcon: [0.20, 0.46]
    WifiNone: [0.20, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Loading](../rhodist-pilot-naive-ui/naive-ui-loading.md) | naive-ui | Vue | 74.4 | Both are images. Both have an icon that can draw a picture, and have an icon in an image and an image. | Only Loading can appear only sometimes, has an image that can carry a label, and has room for content in an image. |
| [Suffix](../rhodist-pilot-naive-ui/naive-ui-suffix.md) | naive-ui | Vue | 69.0 | Both are images. Both have an icon that can draw a picture, and have an icon in an image and an image. | Only Suffix has text that can be disabled, carry a label and be pressed. |
| [Icon](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) | @ant-design/icons | React | 79.4 | Both are images. Both have an icon that can draw a picture, and have an image. | Only this one has an icon in an image. Only Icon has an icon that can be hidden, and has an image that can take focus and be pressed. |
| [NzQrcodeSvg](ng-zorro-antd-nzqrcodesvg.md) | ng-zorro-antd | Angular | 55.5 | Both are images. Both can draw a picture, and have an image. | Only NzQrcodeSvg can go somewhere and appear only sometimes. |
| [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) | @rc-component/qrcode | React | 76.9 | Both are images. Both can draw a picture, and have an image. | Only QRCodeSVG can go somewhere, appear only sometimes and show content. |
| [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can draw a picture, and have an image. | Only CellSignalNone can appear only sometimes, has an image that can show content, and has room for content in an image. |
| [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can draw a picture, and have an image. | Only CellSignalNoneIcon can appear only sometimes, has an image that can show content, and has room for content in an image. |
| [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can draw a picture, and have an image. | Only WifiNone can appear only sometimes, has an image that can show content, and has room for content in an image. |
