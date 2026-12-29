---
name: Upload.Dragger
repository: rhodist-pilot/ant-design
source: components/upload/Dragger.tsx
framework: React
written or installed: written
owner: none
score: 76.75
findings:
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - usage examples
  - usage guidance
very similar components:
  - SilentUploader
  - Upload
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Upload.Dragger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Upload.Dragger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Upload.Dragger"]{1.0000, 0.7006, 0.2211, 0.9385, 0.5000, 1.0000, 1.0000, 0.8000, 0.0119, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 41 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: type, name, defaultFileList, fileList, action, directory, data, method, headers, showUploadList, multiple, accept, beforeUpload, onChange, onDrop, onFocus, listType, className, classNames, styles, rootClassName, onPreview, onDownload, onRemove, supportServerRender, style, disabled, prefixCls, customRequest, withCredentials, openFileDialogOnClick, locale, id, previewFile, iconRender, isImageUrl, progress, itemRender, children, height, hasControlInside. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 243.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 517.3 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 42 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: iconRender (slot). Rename them to match. _Effort: large._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Upload"] --> c["Upload.Dragger"]
  c --> u0["Placeholder"]
```

**Components built on Upload.Dragger**

- [Placeholder](../ant-design-x/ant-design-x-placeholder.md)

## Similarity

```mermaid
quadrantChart
    title Upload.Dragger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Upload.Dragger: [0.93, 0.50] radius: 8, color: #1a7f37
    SilentUploader: [0.88, 0.43]
    Upload: [0.88, 0.60]
    ListItem: [0.62, 0.31]
    UploadList: [0.62, 0.16]
    Placeholder: [0.44, 0.50]
    NzUpload: [0.43, 0.27]
    NzUploadList: [0.42, 0.43]
    Attachments: [0.42, 0.43]
```

The most similar is SilentUploader. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both are text. Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | — |
| [Upload](antd-upload.md) | antd | React | 82.5 | Both are text. Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | — |
| [ListItem](antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only ListItem has a link and room for content. Not found in ListItem: what it is for. |
| [UploadList](antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only UploadList has a link and room for content. Not found in UploadList: what it is for. |
| [Placeholder](../ant-design-x/ant-design-x-placeholder.md) | @ant-design/x | React | 76.6 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Placeholder has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Placeholder: what it is for. |
| [NzUpload](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only NzUpload has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUpload: what it is for. |
| [NzUploadList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one can take drag and drop, and has text that can react to focus and respond to keys. Only NzUploadList has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUploadList: what it is for. |
| [Attachments](../ant-design-x/ant-design-x-attachments.md) | @ant-design/x | React | 72.3 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Attachments has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Attachments: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
