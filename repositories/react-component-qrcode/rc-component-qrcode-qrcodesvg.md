---
name: QRCodeSVG
repository: react-component/qrcode
source: es/QRCodeSVG.js
framework: React
written or installed: installed
owner: none
score: 76.89
findings:
  - component description
  - composed content
  - few inputs
  - import hygiene
  - input documentation
  - required input defaults
  - tree shakability
  - typed inputs
very similar components: none
component version: 2.0.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# QRCodeSVG

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title QRCodeSVG
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["QRCodeSVG"]{1.0000, 1.0000, 0.5800, 0.0000, 0.6667, 0.9167, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, size, level, bgColor, fgColor, includeMargin, minVersion, title, marginSize, imageSettings, boostLevel. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: value, size, level, bgColor, fgColor, includeMargin, minVersion, title, marginSize, imageSettings, boostLevel. _Effort: medium._
- **Input count.** The component takes 11 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 40171 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 5519 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 1.8 KB of code from outside its repository, most of it from @babel/runtime. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'value', 'title', 'marginSize', 'imageSettings', 'boostLevel', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["QRCodeSVG"] --> u0["QRCode"]
```

**Components built on QRCodeSVG**

- [QRCode](../rhodist-pilot-ant-design/antd-qrcode.md)

## Similarity

```mermaid
quadrantChart
    title QRCodeSVG
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    QRCodeSVG: [0.93, 0.50] radius: 8, color: #1a7f37
    NzQrcodeSvg: [0.47, 0.14]
    CellSignalNone: [0.30, 0.34]
    CellSignalNoneIcon: [0.30, 0.34]
    WifiNone: [0.30, 0.34]
    WifiNoneIcon: [0.30, 0.34]
    Acorn: [0.30, 0.34]
    AcornIcon: [0.30, 0.34]
    AddressBook: [0.30, 0.34]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzQrcodeSvg](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodesvg.md) | ng-zorro-antd | Angular | 55.5 | Both are images. Both can go somewhere and appear only sometimes, and have an image that can draw a picture. | Only this one can show content. |
| [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only CellSignalNone has an image that can show content. |
| [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only CellSignalNoneIcon has an image that can show content. |
| [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only WifiNone has an image that can show content. |
| [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only WifiNoneIcon has an image that can show content. |
| [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only Acorn has an image that can show content. |
| [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only AcornIcon has an image that can show content. |
| [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md) | phosphor-svelte | Svelte | 67.1 | Both are images. Both can appear only sometimes and show content, and have an image that can draw a picture. | Only this one can go somewhere. Only AddressBook has an image that can show content. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
