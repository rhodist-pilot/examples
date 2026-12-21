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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: src, show, defaultShow, onUpdate:show, onUpdateShow, onNext, onPrev, onClose. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 130603 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 280.4 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20877 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 49. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 705 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `ImagePreview.tsx:13`: Identifier 'Fragment' is imported but never used.

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: onUpdate:show, onUpdateShow, onNext, onPrev, onClose. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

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
