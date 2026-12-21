---
name: UploadFileList
repository: rhodist-pilot/naive-ui
source: src/upload/src/UploadFileList.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.44
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# UploadFileList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UploadFileList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["UploadFileList"]{1.0000, 1.0000, 0.3000, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 258444 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 39519 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 280.4 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NFadeInExpandTransition"] --> c["UploadFileList"]
  p1["NImageGroup"] --> c
  p2["NUploadTrigger"] --> c
  c --> u0["Upload"]
```

**Components built on UploadFileList**

- [Upload](naive-ui-upload.md)

## Similarity

```mermaid
quadrantChart
    title UploadFileList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UploadFileList: [0.93, 0.50] radius: 8, color: #1a7f37
    ImageGroup: [0.53, 0.40]
    ImagePreview: [0.53, 0.43]
    Image: [0.46, 0.44]
    Upload: [0.38, 0.36]
    UploadTrigger: [0.36, 0.45]
    BackTop: [0.32, 0.41]
    CollapseItem: [0.32, 0.38]
    NotificationProvider: [0.31, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ImageGroup](naive-ui-imagegroup.md) | naive-ui | Vue | 66.1 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one can work in a form. Not found in either: what it is for. |
| [ImagePreview](naive-ui-imagepreview.md) | naive-ui | Vue | 68.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one can work in a form. Not found in either: what it is for. |
| [Image](naive-ui-image.md) | naive-ui | Vue | 68.7 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one can work in a form. Only Image has an image that can load something and carry a label. Not found in either: what it is for. |
| [Upload](naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both can scroll and work in a form, have an image that can take drag and drop, and have text that can be disabled. | Only Upload has a file field that can take chosen kinds of file, take several choices and change a value. Not found in this one: what it is for. |
| [UploadTrigger](naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, and have text that can be disabled, carry a label and be pressed. | Only this one can scroll and work in a form, and has an image that can show an image or media. Not found in either: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll and work in a form, and has an image that can take drag and drop. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [CollapseItem](naive-ui-collapseitem.md) | naive-ui | Vue | 65.4 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can scroll, and has an image that can take drag and drop and show an image or media. Not found in either: what it is for. |
| [NotificationProvider](naive-ui-notificationprovider.md) | naive-ui | Vue | 67.0 | Both can scroll, and have text that can be disabled, carry a label and be pressed. | Only this one can work in a form, and has an image that can take drag and drop and show an image or media. Only NotificationProvider can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
