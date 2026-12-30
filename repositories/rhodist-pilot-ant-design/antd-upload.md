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
rhodist version: source-253f0ffe9790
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

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 28 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 242.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 35.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 517.3 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 44 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 441 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Upload.tsx:111`: useMemo() callbacks must return a value
  - `Upload.tsx:112`: Cannot call impure function during render
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 41 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: iconRender (slot). Rename them to match. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: type, className, rootClassName, supportServerRender, style, prefixCls, locale, id, children, hasControlInside. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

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
| [ListItem](antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.9 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only ListItem has a link and room for content. Not found in ListItem: what it is for. |
| [UploadList](antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only UploadList has a link and room for content. Not found in UploadList: what it is for. |
| [Placeholder](../ant-design-x/ant-design-x-placeholder.md) | @ant-design/x | React | 76.6 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Placeholder has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Placeholder: what it is for. |
| [NzUpload](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only NzUpload has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUpload: what it is for. |
| [NzUploadList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one can take drag and drop, and has text that can react to focus and respond to keys. Only NzUploadList has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUploadList: what it is for. |
| [Attachments](../ant-design-x/ant-design-x-attachments.md) | @ant-design/x | React | 72.3 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Attachments has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Attachments: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
