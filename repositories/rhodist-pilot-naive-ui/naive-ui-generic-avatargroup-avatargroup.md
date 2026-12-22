---
name: AvatarGroup
repository: rhodist-pilot/naive-ui
source: generic/AvatarGroup.vue
framework: Vue
written or installed: written
author: 07akioni
score: 70.3
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - test existence
  - tree shakability
  - usage examples
  - usage guidance
very similar components:
  - AvatarGroup · naive-ui
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# AvatarGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarGroup
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["AvatarGroup"]{1.0000, 1.0000, 0.3000, 0.0000, 0.1667, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["NAvatarGroup"] --> c["AvatarGroup"]
```

## Similarity

```mermaid
quadrantChart
    title AvatarGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarGroup · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarGroup · naive-ui: [0.89, 0.51]
    Avatar · naive-ui: [0.54, 0.34]
    Avatar · antd: [0.47, 0.65]
    Avatar.Group: [0.47, 0.54]
    NzAvatar: [0.43, 0.54]
    NzListItemMetaAvatar: [0.43, 0.46]
    NzListItemMeta: [0.37, 0.49]
    FileUpload.PreviewImage: [0.37, 0.70]
```

The most similar is AvatarGroup · naive-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarGroup · naive-ui](naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) | naive-ui | Vue | 71.0 | Both are groups. Both have an image that can load something and show an image or media, have a group that can show content, and have text that can show content. | — |
| [Avatar · naive-ui](naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | This one is a group and Avatar · naive-ui is text. Only this one has a group that can show content, and has text in a group and room for content in a group. |
| [Avatar · antd](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | This one is a group and Avatar · antd is text. Only this one has a group that can show content, and has text in a group and room for content in a group. Only Avatar · antd has an image that can carry a label. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only Avatar.Group has an image that can carry a label, and has text and room for content. Not found in Avatar.Group: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzAvatar has an image that can carry a label, and has text and room for content. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzListItemMetaAvatar has an image that can carry a label, and has text and room for content. Not found in NzListItemMetaAvatar: what it is for. |
| [NzListItemMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzListItemMeta has a heading that can show content, has an image that can carry a label, and has room for content in a heading. Not found in NzListItemMeta: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one has a group that can show content, has text that can show content, and has text in a group. Only FileUpload.PreviewImage has an image that can carry a label. Not found in FileUpload.PreviewImage: what it is for. |
