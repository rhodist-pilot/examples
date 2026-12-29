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
rhodist version: source-104857db1256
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

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, upload, visible, className, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.3 KB of code from outside its repository, mostly from @babel/runtime. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
