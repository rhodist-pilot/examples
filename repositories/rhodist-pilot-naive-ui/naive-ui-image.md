---
name: Image
repository: rhodist-pilot/naive-ui
source: src/image/src/Image.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 68.66
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Image

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Image
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Image"]{1.0000, 1.0000, 0.7213, 0.2143, 0.0000, 0.5000, 0.8250, 1.0000, 0.6667, 0.6250, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: alt, height, imgProps, previewedImgProps, lazy, intersectionObserverOptions, objectFit, previewSrc, fallbackSrc, width, src, previewDisabled, loadDescription, onError, onLoad. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 146.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 280.4 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 23.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: height, imgProps, previewedImgProps, intersectionObserverOptions, objectFit, width, onError, onLoad. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NImagePreview"] --> c["Image"]
  c --> u0["UploadFile"]
```

**Components built on Image**

- [UploadFile](naive-ui-uploadfile.md)

## Similarity

```mermaid
quadrantChart
    title Image
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Image: [0.93, 0.50] radius: 8, color: #1a7f37
    ImageGroup: [0.51, 0.46]
    ImagePreview: [0.51, 0.49]
    UploadFileList: [0.46, 0.56]
    UploadTrigger: [0.36, 0.52]
    Upload: [0.35, 0.43]
    UploadFile: [0.34, 0.41]
    Suffix: [0.32, 0.51]
    ExpandTrigger: [0.31, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ImageGroup](naive-ui-imagegroup.md) | naive-ui | Vue | 66.1 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has an image that can load something and carry a label. Not found in either: what it is for. |
| [ImagePreview](naive-ui-imagepreview.md) | naive-ui | Vue | 68.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has an image that can load something and carry a label. Not found in either: what it is for. |
| [UploadFileList](naive-ui-uploadfilelist.md) | naive-ui | Vue | 72.4 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has an image that can load something and carry a label. Only UploadFileList can work in a form. Not found in either: what it is for. |
| [UploadTrigger](naive-ui-uploadtrigger.md) | naive-ui | Vue | 69.7 | Both can take drag and drop, and have text that can be disabled, carry a label and be pressed. | Only this one can scroll, and has an image that can load something and show an image or media. Not found in either: what it is for. |
| [Upload](naive-ui-upload.md) | naive-ui | Vue | 64.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has an image that can load something and carry a label. Only Upload has a file field that can take chosen kinds of file, take several choices and change a value. Not found in this one: what it is for. |
| [UploadFile](naive-ui-uploadfile.md) | naive-ui | Vue | 63.4 | Both can scroll, have an image that can take drag and drop and load something, and have text that can be disabled. | Only UploadFile can keep a value within limits, has a link that can open somewhere else, and has a button that can react to focus. Not found in either: what it is for. |
| [Suffix](naive-ui-suffix.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an image that can take drag and drop and load something. Not found in this one: what it is for. |
| [ExpandTrigger](naive-ui-expandtrigger.md) | naive-ui | Vue | 63.8 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can scroll, and has an image that can take drag and drop and load something. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
