---
name: Upload
repository: rhodist-pilot/ant-design
source: components/upload/Upload.tsx
framework: React
written or installed: written
owner: none
score: 82.48
findings:
  - component description
  - edge case coverage
  - empty state handling
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - small files
very similar components:
  - SilentUploader
  - Upload.Dragger
component version: 6.7.2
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
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Upload"]{1.0000, 0.7311, 0.7515, 0.9385, 0.5000, 0.7108, 1.0000, 0.8000, 0.3268, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 28 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 242680 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 35814 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 517.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 44. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 441 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `Upload.tsx:111`: useMemo() callbacks must return a value
  - `Upload.tsx:112`: Cannot call impure function during render
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 41 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: iconRender (slot). _Effort: large._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: type, name, defaultFileList, fileList, action, directory, data, method, headers, showUploadList, multiple, accept, beforeUpload, onChange, onDrop, onFocus, listType, className, classNames, styles, rootClassName, onPreview, onDownload, onRemove, supportServerRender, style, disabled, prefixCls, customRequest, withCredentials, openFileDialogOnClick, locale, id, previewFile, iconRender, isImageUrl, progress, itemRender, children, hasControlInside. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RcUpload"] --> c["Upload"]
  p1["UploadList"] --> c
  c --> u0["SilentUploader"]
  c --> u1["Upload.Dragger"]
```

**Components built on Upload**

- [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md)
- [Upload.Dragger](antd-upload-dragger.md)

## Similarity

```mermaid
quadrantChart
    title Upload
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Upload: [0.93, 0.50] radius: 8, color: #1a7f37
    SilentUploader: [0.88, 0.33]
    Upload.Dragger: [0.88, 0.40]
    ListItem: [0.62, 0.22]
    UploadList: [0.62, 0.07]
    Placeholder: [0.44, 0.40]
    NzUpload: [0.43, 0.17]
    NzUploadList: [0.42, 0.34]
    Attachments: [0.42, 0.33]
```

The most similar is SilentUploader. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both are text. Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | — |
| [Upload.Dragger](antd-upload-dragger.md) | antd | React | 76.8 | Both are text. Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | — |
| [ListItem](antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only ListItem has a link and room for content. Not found in ListItem: what it is for. |
| [UploadList](antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only UploadList has a link and room for content. Not found in UploadList: what it is for. |
| [Placeholder](../ant-design-x/ant-design-x-placeholder.md) | @ant-design/x | React | 76.6 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Placeholder has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Placeholder: what it is for. |
| [NzUpload](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only NzUpload has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUpload: what it is for. |
| [NzUploadList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one can take drag and drop, and has text that can react to focus and respond to keys. Only NzUploadList has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUploadList: what it is for. |
| [Attachments](../ant-design-x/ant-design-x-attachments.md) | @ant-design/x | React | 72.3 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Attachments has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Attachments: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
