---
name: UploadList
repository: rhodist-pilot/ant-design
source: components/upload/UploadList/index.tsx
framework: React
written or installed: written
owner: none
score: 56.42
findings:
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
  - ssr compatibility
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components:
  - ListItem
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# UploadList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title UploadList
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["UploadList"]{1.0000, 0.7173, 0.2143, 0.0000, 0.5000, 0.7417, 1.0000, 0.0000, 0.2167, 0.6250, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: classNames, styles, listType, onPreview, onDownload, onRemove, items, progress, prefixCls, className, showRemoveIcon, showDownloadIcon, showPreviewIcon, removeIcon, downloadIcon, previewIcon, extra, locale, previewFile, iconRender, isImageUrl, appendAction, appendActionVisible, itemRender, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 212.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 31.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 499.7 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: iconRender (slot), appendAction (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.tsx:78`: React Hook useEffect has a missing dependency: 'forceUpdate'
  - `index.tsx:84`: Calling setState synchronously within an effect can trigger cascading renders
  - `index.tsx:182`: Using a spread operator here creates a new array unnecessarily.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CSSMotion"] --> c["UploadList"]
  p1["CSSMotionList"] --> c
  p2["ListItem"] --> c
  c --> u0["Upload"]
```

**Components built on UploadList**

- [Upload](antd-upload.md)

## Similarity

```mermaid
quadrantChart
    title UploadList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    UploadList: [0.93, 0.50] radius: 8, color: #1a7f37
    ListItem: [0.76, 0.65]
    SilentUploader: [0.62, 0.77]
    Upload: [0.62, 0.93]
    Upload.Dragger: [0.62, 0.84]
    NzUploadList: [0.44, 0.77]
    NzUpload: [0.43, 0.61]
    NzAnchorLink: [0.40, 0.81]
    NzCodeBox: [0.37, 0.57]
```

The most similar is ListItem. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ListItem](antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Not found in either: what it is for. |
| [SilentUploader](../ant-design-x/ant-design-x-silentuploader.md) | @ant-design/x | React | 72.5 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one has a link and room for content. Only SilentUploader can take drag and drop, and has text that can react to focus. Not found in this one: what it is for. |
| [Upload](antd-upload.md) | antd | React | 82.5 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one has a link and room for content. Only Upload can take drag and drop, and has text that can react to focus. Not found in this one: what it is for. |
| [Upload.Dragger](antd-upload-dragger.md) | antd | React | 76.8 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one has a link and room for content. Only Upload.Dragger can take drag and drop, and has text that can react to focus. Not found in this one: what it is for. |
| [NzUploadList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can respond to keys and take focus, and has a link. Only NzUploadList has a link that can download a file, and has a button that can carry a label and show content. Not found in either: what it is for. |
| [NzUpload](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can respond to keys and take focus. Only NzUpload can take drag and drop, has a link that can download a file, and has a button that can carry a label. Not found in either: what it is for. |
| [NzAnchorLink](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzanchorlink.md) | ng-zorro-antd | Angular | 75.3 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one has text that can respond to keys, take focus and carry a label. Not found in this one: what it is for. |
| [NzCodeBox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodebox.md) | ng-zorro-antd | Angular | 60.7 | Both can show an image or media, have a link that can open somewhere else and go somewhere, and have text that can be pressed. | Only this one has text that can respond to keys and take focus, and has a link in text. Only NzCodeBox has a link in a region and room for content in a region. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
