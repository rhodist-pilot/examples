---
name: ListItem
repository: rhodist-pilot/ant-design
source: components/upload/UploadList/ListItem.tsx
framework: React
written or installed: written
owner: none
score: 65.58
findings:
  - component description
  - edge case coverage
  - empty state handling
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - semantic elements
  - simple functions
  - small files
  - test existence
  - translatable text
  - usage examples
  - usage guidance
  - validated urls
very similar components:
  - UploadList
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ListItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ListItem"]{0.9625, 1.0000, 0.6000, 0.2143, 0.0000, 0.5000, 0.6628, 1.0000, 0.7111, 0.3750, 1.0000, 1.0000, 0.8696}
  max 1
  min 0
  showLegend false
```

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, style, classNames, styles, locale, file, items, listType, isImgUrl, showRemoveIcon, showDownloadIcon, showPreviewIcon, removeIcon, downloadIcon, previewIcon, extra, iconRender, actionIconRender, itemRender, onPreview, hasPreview, onClose, onDownload, progress. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 143.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 489.9 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 22.0 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: iconRender (slot), actionIconRender (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 53 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 314 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `ListItem.tsx:100`: React Hook useEffect has a missing dependency: 'setShowProgress'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Security

- **Unsafe URLs.** The component puts unchecked values in web addresses, which could send people to a harmful site. Check each value before using it. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["ListItem"]
  p1["DeleteOutlined"] --> c
  p2["DownloadOutlined"] --> c
  p3["EyeOutlined"] --> c
  p4["Tooltip"] --> c
  c --> u0["UploadList"]
```

**Components built on ListItem**

- [UploadList](antd-uploadlist.md)

## Similarity

```mermaid
quadrantChart
    title ListItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListItem: [0.93, 0.50] radius: 8, color: #1a7f37
    UploadList: [0.76, 0.35]
    SilentUploader: [0.62, 0.61]
    Upload: [0.62, 0.78]
    Upload.Dragger: [0.62, 0.69]
    NzUploadList: [0.44, 0.62]
    NzUpload: [0.43, 0.45]
    NzAnchorLink: [0.40, 0.66]
    NzCodeBox: [0.37, 0.42]
```

The most similar is UploadList. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [UploadList](antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Not found in either: what it is for. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one has a link and room for content. Only SilentUploader can take drag and drop, and has text that can react to focus. Not found in this one: what it is for. |
| [Upload](antd-upload.md) | antd | React | 82.5 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one has a link and room for content. Only Upload can take drag and drop, and has text that can react to focus. Not found in this one: what it is for. |
| [Upload.Dragger](antd-upload-dragger.md) | antd | React | 76.8 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one has a link and room for content. Only Upload.Dragger can take drag and drop, and has text that can react to focus. Not found in this one: what it is for. |
| [NzUploadList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can respond to keys and take focus, and has a link. Only NzUploadList has a link that can download a file, and has a button that can carry a label and show content. Not found in either: what it is for. |
| [NzUpload](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can respond to keys and take focus. Only NzUpload can take drag and drop, has a link that can download a file, and has a button that can carry a label. Not found in either: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can respond to keys, take focus and carry a label. Not found in this one: what it is for. |
| [NzCodeBox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both can show an image or media, have a link that can open somewhere else and go somewhere, and have text that can be pressed. | Only this one has text that can respond to keys and take focus, and has a link in text. Only NzCodeBox has a link in a region and room for content in a region. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
