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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: name, accept, action, customRequest, directory, directoryDnd, method, multiple, showFileList, data, headers, withCredentials, responseType, disabled, onChange, onRemove, onFinish, onError, onRetry, onBeforeUpload, isErrorState, customDownload, defaultUpload, fileList, onUpdate:fileList, onUpdateFileList, fileListClass, fileListStyle, defaultFileList, showCancelButton, showRemoveButton, showDownloadButton, showRetryButton, showPreviewButton, alwaysShowActions, listType, onPreview, shouldUseThumbnailUrl, createThumbnailUrl, abstract, max, showTrigger, imageGroupProps, inputProps, triggerClass, triggerStyle, renderIcon. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 291.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 44.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 280.4 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 43 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 809 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Upload.tsx:37`: Identifier 'Fragment' is imported but never used.

#### API Design

- **Input count.** The component takes 48 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: customRequest, data, headers, responseType, disabled, onChange, onRemove, onFinish, onError, onRetry, onBeforeUpload, isErrorState, onDownload, customDownload, fileList, onUpdate:fileList, onUpdateFileList, fileListStyle, defaultFileList, listType, onPreview, shouldUseThumbnailUrl, createThumbnailUrl, imageGroupProps, inputProps, triggerStyle, renderIcon. Add a type to each one. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: showFileList / showCancelButton / showRemoveButton / showDownloadButton / showRetryButton / showPreviewButton / showTrigger. Combine them into a single input that lists the options. _Effort: large._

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
