---
name: NzQrcodeSvg
repository: rhodist-pilot/ng-zorro-antd
source: components/qr-code/qrcode-svg.component.ts
framework: Angular
written or installed: written
owner: "@OriginRing"
score: 55.53
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - image name
  - input defaults
  - input documentation
  - labels from page
  - null tolerance
  - semantic elements
  - state coverage
  - text overflow handling
  - theme compatibility
  - tree shakability
  - typography tokens
  - usage examples
  - usage guidance
  - validated urls
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# NzQrcodeSvg

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzQrcodeSvg
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzQrcodeSvg"]{0.3750, 0.2743, 0.9778, 0.0000, 0.4000, 0.5952, 1.0000, 1.0000, 0.0000, 0.8889, 0.7500, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: icon, color, bgColor, imageSettings, size, margin, calculatedImageSettings, cells, numCells. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Typography tokens.** Replace hardcoded font properties with typography tokens so type hierarchy stays consistent across components. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._
- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 44019 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6226 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Security

- **Unsafe URLs.** Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["NzQrcodeSvg"] --> u0["NzQRCode"]
```

**Components built on NzQrcodeSvg**

- [NzQRCode](ng-zorro-antd-nzqrcode.md)

## Similarity

```mermaid
quadrantChart
    title NzQrcodeSvg
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzQrcodeSvg: [0.93, 0.50] radius: 8, color: #1a7f37
    QRCodeSVG: [0.47, 0.86]
    CellSignalNone: [0.30, 0.69]
    CellSignalNoneIcon: [0.30, 0.69]
    WifiNone: [0.30, 0.69]
    WifiNoneIcon: [0.30, 0.69]
    Acorn: [0.30, 0.69]
    AcornIcon: [0.30, 0.69]
    AddressBook: [0.30, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) | @rc-component/qrcode | React | 76.9 | Both are images. Both can go somewhere and appear only sometimes, and have an image that can draw a picture. | Only QRCodeSVG can show content. |
| [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only CellSignalNone has an image that can show content. |
| [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only CellSignalNoneIcon has an image that can show content. |
| [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only WifiNone has an image that can show content. |
| [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only WifiNoneIcon has an image that can show content. |
| [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only Acorn has an image that can show content. |
| [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only AcornIcon has an image that can show content. |
| [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes, and have an image that can draw a picture. | Only this one can go somewhere. Only AddressBook has an image that can show content. |
