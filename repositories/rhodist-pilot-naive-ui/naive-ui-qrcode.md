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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, color, backgroundColor, iconSrc, iconSize, iconBackgroundColor, iconBorderRadius, size, padding, errorCorrectionLevel, type. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 57679 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 100.3 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8460 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 28. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 331 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### API Design

- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: padding. _Effort: medium._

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
