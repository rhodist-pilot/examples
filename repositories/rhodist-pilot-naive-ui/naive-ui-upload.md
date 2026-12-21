---
name: Upload
repository: rhodist-pilot/naive-ui
source: src/upload/src/Upload.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.18
findings:
  - boolean input hygiene
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Upload

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Upload
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Upload"]{1.0000, 1.0000, 0.6168, 0.2202, 0.0000, 0.5000, 0.6086, 1.0000, 0.3750, 0.6000, 1.0000, 1.0000}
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
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: name, accept, action, customRequest, directory, directoryDnd, method, multiple, showFileList, data, headers, withCredentials, responseType, disabled, onChange, onRemove, onFinish, onError, onRetry, onBeforeUpload, isErrorState, customDownload, defaultUpload, fileList, onUpdate:fileList, onUpdateFileList, fileListClass, fileListStyle, defaultFileList, showCancelButton, showRemoveButton, showDownloadButton, showRetryButton, showPreviewButton, alwaysShowActions, listType, onPreview, shouldUseThumbnailUrl, createThumbnailUrl, abstract, max, showTrigger, imageGroupProps, inputProps, triggerClass, triggerStyle, renderIcon. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 12 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 291503 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 44462 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 280.4 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 43. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 809 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `Upload.tsx:37`: Identifier 'Fragment' is imported but never used.

#### API Design

- **Input count.** The component takes 48 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: customRequest, data, headers, responseType, disabled, onChange, onRemove, onFinish, onError, onRetry, onBeforeUpload, isErrorState, onDownload, customDownload, fileList, onUpdate:fileList, onUpdateFileList, fileListStyle, defaultFileList, listType, onPreview, shouldUseThumbnailUrl, createThumbnailUrl, imageGroupProps, inputProps, triggerStyle, renderIcon. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showFileList / showCancelButton / showRemoveButton / showDownloadButton / showRetryButton / showPreviewButton / showTrigger. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NUploadFileList"] --> c["Upload"]
  p1["NUploadTrigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Upload
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Upload · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    AjaxUploader: [0.41, 0.55]
    Upload · rc-component/upload: [0.41, 0.61]
    UploadFileList: [0.38, 0.64]
    ImageGroup: [0.38, 0.53]
    ImagePreview: [0.38, 0.57]
    FileUpload: [0.36, 0.77]
    Image: [0.35, 0.57]
    ThemeEditor: [0.32, 0.44]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) | @rc-component/upload | React | 67.5 | Both are file fields. Both can work in a form, and have a file field that can take chosen kinds of file, take several choices and change a value. | Only this one can scroll, has an image that can take drag and drop, and has text that can be disabled. Only AjaxUploader has a file field that can be disabled. |
| [Upload · @rc-component/upload](../react-component-upload/rc-component-upload-upload.md) | @rc-component/upload | React | 70.6 | Both are file fields. Both can work in a form, and have a file field that can take chosen kinds of file, take several choices and change a value. | Only this one can scroll, has an image that can take drag and drop, and has text that can be disabled. Only Upload · @rc-component/upload has a file field that can be disabled. |
| [UploadFileList](naive-ui-uploadfilelist.md) | naive-ui | Vue | 72.4 | Both can scroll and work in a form, have an image that can take drag and drop, and have text that can be disabled. | Only this one has a file field that can take chosen kinds of file, take several choices and change a value. Not found in UploadFileList: what it is for. |
| [ImageGroup](naive-ui-imagegroup.md) | naive-ui | Vue | 66.1 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has a file field that can take chosen kinds of file, take several choices and change a value. Not found in ImageGroup: what it is for. |
| [ImagePreview](naive-ui-imagepreview.md) | naive-ui | Vue | 68.2 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has a file field that can take chosen kinds of file, take several choices and change a value. Not found in ImagePreview: what it is for. |
| [FileUpload](../rhodist-pilot-spark-web/spark-ui-components-fileupload.md) | @spark-ui/components | React | 80.2 | Both are file fields. Both can work in a form, and have a file field that can take chosen kinds of file, take several choices and change a value. | Only this one can scroll, has an image that can take drag and drop, and has text that can be disabled. Only FileUpload has a file field that can carry a description, take focus and be marked invalid. |
| [Image](naive-ui-image.md) | naive-ui | Vue | 68.7 | Both can scroll, have an image that can take drag and drop, and have text that can be disabled and carry a label. | Only this one has a file field that can take chosen kinds of file, take several choices and change a value. Only Image has an image that can load something and carry a label. Not found in Image: what it is for. |
| [ThemeEditor](naive-ui-themeeditor.md) | naive-ui | Vue | 60.7 | Both are file fields. Both can scroll and work in a form, have a file field that can change a value, and have text that can be disabled. | Only this one has a file field that can take chosen kinds of file and take several choices, and has an image that can take drag and drop. Only ThemeEditor has a text field that can set how many lines it shows, limit its length and take focus when shown. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
