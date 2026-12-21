---
name: ImageGroup
repository: rhodist-pilot/naive-ui
source: src/image/src/ImageGroup.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.14
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ImageGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ImageGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ImageGroup"]{1.0000, 0.7736, 0.2143, 0.0000, 0.5000, 0.8750, 1.0000, 0.8889, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: srcList, current, defaultCurrent, show, defaultShow, onUpdateShow, onUpdate:show, onUpdateCurrent, onUpdate:current. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 136707 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 280.4 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21655 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: srcList, onUpdateShow, onUpdate:show, onUpdateCurrent, onUpdate:current. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `ImageGroup.tsx:186`: Expected expression to be used
  - `ImageGroup.tsx:190`: Expected expression to be used

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NImagePreview"] --> c["ImageGroup"]
  c --> u0["UploadFileList"]
```

**Components built on ImageGroup**

- [UploadFileList](naive-ui-uploadfilelist.md)

## Similarity

```mermaid
quadrantChart
    title ImageGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ImageGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ImagePreview: [0.60, 0.53]
    UploadFileList: [0.53, 0.61]
    Image: [0.51, 0.54]
    UploadTrigger: [0.42, 0.56]
    Upload: [0.38, 0.47]
    BackTop: [0.37, 0.51]
    NMenuOption: [0.36, 0.61]
    NotificationProvider: [0.35, 0.52]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ImagePreview](naive-ui-imagepreview.md) | naive-ui | Vue | 68.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Not found in either: what it is for. |
| [UploadFileList](naive-ui-uploadfilelist.md) | naive-ui | Vue | 72.4 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only UploadFileList can work in a form. Not found in either: what it is for. |
| [Image](naive-ui-image.md) | naive-ui | Vue | 68.7 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only Image has an image that can load something and carry a label. Not found in either: what it is for. |
| [UploadTrigger](naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, and have text that can be disabled, carry a label and be pressed. | Only this one can scroll and appear elsewhere on the page, and has an image that can show an image or media. Not found in either: what it is for. |
| [Upload](naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only Upload has a file field that can take chosen kinds of file, take several choices and change a value. Not found in this one: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an image that can take drag and drop and show an image or media. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [NMenuOption](naive-ui-nmenuoption.md) | naive-ui | Vue | 72.8 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an image that can take drag and drop and show an image or media. Not found in this one: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one has an image that can take drag and drop and show an image or media, and has an icon that can draw a picture. Only NotificationProvider can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
