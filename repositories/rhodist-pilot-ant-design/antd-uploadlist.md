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
rhodist version: source-28849daf2d67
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, listType, onPreview, onDownload, onRemove, items, progress, prefixCls, className, showRemoveIcon, showDownloadIcon, showPreviewIcon, removeIcon, downloadIcon, previewIcon, extra, locale, previewFile, iconRender, isImageUrl, appendAction, appendActionVisible, itemRender, disabled. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 212234 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 31616 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 499.7 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: iconRender (slot), appendAction (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 24. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `index.tsx:78`: React Hook useEffect has a missing dependency: 'forceUpdate'
  - `index.tsx:84`: Calling setState synchronously within an effect can trigger cascading renders
  - `index.tsx:182`: Using a spread operator here creates a new array unnecessarily.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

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
