---
name: ImagePreview
repository: rhodist-pilot/naive-ui
source: src/image/src/ImagePreview.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.16
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - input documentation
  - simple functions
  - small files
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ImagePreview

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ImagePreview
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ImagePreview"]{1.0000, 1.0000, 0.6563, 0.2143, 0.0000, 0.5000, 0.6375, 1.0000, 1.0000, 0.6250, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: src, show, defaultShow, onUpdate:show, onUpdateShow, onNext, onPrev, onClose. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 130.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 280.4 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 49 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 705 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `ImagePreview.tsx:13`: Identifier 'Fragment' is imported but never used.

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: onUpdate:show, onUpdateShow, onNext, onPrev, onClose. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DownloadIcon"] --> c["ImagePreview"]
  p1["LazyTeleport"] --> c
  p2["NBaseIcon"] --> c
  p3["NTooltip"] --> c
  p4["ResizeSmallIcon"] --> c
  p5["RotateClockwiseIcon"] --> c
  p6["RotateCounterclockwiseIcon"] --> c
  p7["ZoomInIcon"] --> c
  p8["ZoomOutIcon"] --> c
  c --> u0["Image"]
  c --> u1["ImageGroup"]
```

**Components built on ImagePreview**

- [Image](naive-ui-image.md)
- [ImageGroup](naive-ui-imagegroup.md)

## Similarity

```mermaid
quadrantChart
    title ImagePreview
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ImagePreview: [0.93, 0.50] radius: 8, color: #1a7f37
    ImageGroup: [0.60, 0.47]
    UploadFileList: [0.53, 0.57]
    Image: [0.51, 0.51]
    UploadTrigger: [0.42, 0.53]
    Upload: [0.38, 0.43]
    BackTop: [0.37, 0.48]
    NMenuOption: [0.36, 0.58]
    NotificationProvider: [0.35, 0.48]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ImageGroup](naive-ui-imagegroup.md) | naive-ui | Vue | 66.1 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Not found in either: what it is for. |
| [UploadFileList](naive-ui-uploadfilelist.md) | naive-ui | Vue | 72.4 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only UploadFileList can work in a form. Not found in either: what it is for. |
| [Image](naive-ui-image.md) | naive-ui | Vue | 68.7 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only Image has an image that can load something and carry a label. Not found in either: what it is for. |
| [UploadTrigger](naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, and have text that can be disabled, carry a label and be pressed. | Only this one can scroll and appear elsewhere on the page, and has an image that can show an image or media. Not found in either: what it is for. |
| [Upload](naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only Upload has a file field that can take chosen kinds of file, take several choices and change a value. Not found in this one: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an image that can take drag and drop and show an image or media. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [NMenuOption](naive-ui-nmenuoption.md) | naive-ui | Vue | 72.8 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an image that can take drag and drop and show an image or media. Not found in this one: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has an image that can take drag and drop and show an image or media, and has an icon that can draw a picture. Only NotificationProvider can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
