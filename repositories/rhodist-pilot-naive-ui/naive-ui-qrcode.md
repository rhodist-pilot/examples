---
name: QrCode
repository: rhodist-pilot/naive-ui
source: src/qr-code/src/QrCode.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.75
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - image name
  - input documentation
  - semantic elements
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# QrCode

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QrCode
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["QrCode"]{0.4615, 1.0000, 0.9436, 0.2143, 0.0000, 0.5000, 0.7664, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, color, backgroundColor, iconSrc, iconSize, iconBackgroundColor, iconBorderRadius, size, padding, errorCorrectionLevel, type. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 57.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 100.3 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 8.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 28 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 331 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: padding. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title QrCode
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QrCode: [0.93, 0.50] radius: 8, color: #1a7f37
    CellSignalNone: [0.40, 0.51]
    CellSignalNoneIcon: [0.40, 0.51]
    WifiNone: [0.40, 0.51]
    WifiNoneIcon: [0.40, 0.51]
    Acorn: [0.39, 0.51]
    AcornIcon: [0.39, 0.51]
    AddressBook: [0.39, 0.51]
    AddressBookIcon: [0.39, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only CellSignalNone has room for content in an image. Not found in this one: what it is for. |
| [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only CellSignalNoneIcon has room for content in an image. Not found in this one: what it is for. |
| [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only WifiNone has room for content in an image. Not found in this one: what it is for. |
| [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only WifiNoneIcon has room for content in an image. Not found in this one: what it is for. |
| [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only Acorn has room for content in an image. Not found in this one: what it is for. |
| [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only AcornIcon has room for content in an image. Not found in this one: what it is for. |
| [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only AddressBook has room for content in an image. Not found in this one: what it is for. |
| [AddressBookIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbookicon.md) | phosphor-svelte | Svelte | 67.1 | Both can appear only sometimes, and have an image that can show content and draw a picture. | Only AddressBookIcon has room for content in an image. Not found in this one: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
