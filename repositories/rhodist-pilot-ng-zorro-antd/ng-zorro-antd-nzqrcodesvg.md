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
rhodist version: source-104857db1256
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

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: icon, color, bgColor, imageSettings, size, margin, calculatedImageSettings, cells, numCells. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._

#### Design Token Compliance

- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Typography tokens.** Some text styles are hardcoded, so they won't change with the design system. Use design tokens for fonts and text sizes. _Effort: small._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._
- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 44.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
