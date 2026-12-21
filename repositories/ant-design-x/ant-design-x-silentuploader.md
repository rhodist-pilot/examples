---
name: SilentUploader
repository: ant-design/x
source: es/attachments/SilentUploader.js
framework: React
written or installed: installed
owner: none
score: 72.45
findings:
  - component description
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
very similar components:
  - Upload
  - Upload.Dragger
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# SilentUploader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SilentUploader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SilentUploader"]{1.0000, 0.8333, 0.0000, 0.5000, 0.9167, 1.0000, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, upload, visible, className, style. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 13 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.3 KB of code from outside its repository, most of it from @babel/runtime. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Upload"] --> c["SilentUploader"]
  c --> u0["Attachments"]
```

**Components built on SilentUploader**

- [Attachments](ant-design-x-attachments.md)

## Similarity

```mermaid
quadrantChart
    title SilentUploader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SilentUploader: [0.93, 0.50] radius: 8, color: #1a7f37
    Upload: [0.88, 0.67]
    Upload.Dragger: [0.88, 0.57]
    ListItem: [0.62, 0.39]
    UploadList: [0.62, 0.23]
    Placeholder: [0.44, 0.57]
    NzUpload: [0.43, 0.34]
    NzUploadList: [0.42, 0.50]
    Attachments: [0.42, 0.50]
```

The most similar is Upload. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Upload](../rhodist-pilot-ant-design/antd-upload.md) | antd | React | 82.5 | Both are text. Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | — |
| [Upload.Dragger](../rhodist-pilot-ant-design/antd-upload-dragger.md) | antd | React | 76.8 | Both are text. Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | — |
| [ListItem](../rhodist-pilot-ant-design/antd-components-upload-uploadlist-listitem-listitem.md) | antd | React | 65.6 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only ListItem has a link and room for content. Not found in ListItem: what it is for. |
| [UploadList](../rhodist-pilot-ant-design/antd-uploadlist.md) | antd | React | 56.4 | Both have a link that can carry a label, open somewhere else and be pressed, and have text that can respond to keys. | Only this one can take drag and drop, and has text that can react to focus. Only UploadList has a link and room for content. Not found in UploadList: what it is for. |
| [Placeholder](ant-design-x-placeholder.md) | @ant-design/x | React | 76.6 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Placeholder has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Placeholder: what it is for. |
| [NzUpload](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzupload.md) | ng-zorro-antd | Angular | 62.8 | Both can take drag and drop, and have a link that can carry a label, open somewhere else and be pressed. | Only this one has text that can react to focus, respond to keys and take focus. Only NzUpload has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUpload: what it is for. |
| [NzUploadList](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzuploadlist.md) | ng-zorro-antd | Angular | 72.7 | Both have a link that can carry a label, open somewhere else, be pressed and show content. | Only this one can take drag and drop, and has text that can react to focus and respond to keys. Only NzUploadList has a link that can download a file, and has a button that can carry a label and show content. Not found in NzUploadList: what it is for. |
| [Attachments](ant-design-x-attachments.md) | @ant-design/x | React | 72.3 | Both can take drag and drop, have a link that can carry a label, and have text that can react to focus and respond to keys. | Only Attachments has an article that can show content, has text that can react to hover, and has a text field that can show content. Not found in Attachments: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
