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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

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
    CellSignalNone: [0.20, 0.52]
    CellSignalNoneIcon: [0.20, 0.52]
    WifiNone: [0.20, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Loading](../rhodist-pilot-naive-ui/naive-ui-loading.md) | naive-ui | Vue | 74.4 | Both are images. Both have an icon that can draw a picture, and have an icon in an image and an image. | Only Loading can appear only sometimes, has an image that can carry a label, and has room for content in an image. |
| [Suffix](../rhodist-pilot-naive-ui/naive-ui-suffix.md) | naive-ui | Vue | 69.0 | Both are images. Both have an icon that can draw a picture, and have an icon in an image and an image. | Only Suffix has text that can be disabled, carry a label and be pressed. |
| [Icon](../ant-design-ant-design-icons/ant-design-icons-es-components-icon-icon.md) | @ant-design/icons | React | 79.4 | Both are images. Both have an icon that can draw a picture, and have an image. | Only this one has an icon in an image. Only Icon has an icon that can be hidden, and has an image that can take focus and be pressed. |
| [NzQrcodeSvg](ng-zorro-antd-nzqrcodesvg.md) | ng-zorro-antd | Angular | 55.5 | Both are images. Both can draw a picture, and have an image. | Only NzQrcodeSvg can go somewhere and appear only sometimes. |
| [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) | @rc-component/qrcode | React | 76.9 | Both are images. Both can draw a picture, and have an image. | Only QRCodeSVG can go somewhere, appear only sometimes and show content. |
| [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 70.5 | Both are images. Both can draw a picture, and have an image. | Only CellSignalNone can appear only sometimes, has an image that can show content, and has room for content in an image. |
| [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 70.5 | Both are images. Both can draw a picture, and have an image. | Only CellSignalNoneIcon can appear only sometimes, has an image that can show content, and has room for content in an image. |
| [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 70.5 | Both are images. Both can draw a picture, and have an image. | Only WifiNone can appear only sometimes, has an image that can show content, and has room for content in an image. |
