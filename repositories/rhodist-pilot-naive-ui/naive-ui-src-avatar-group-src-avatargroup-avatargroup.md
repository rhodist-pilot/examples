---
name: AvatarGroup
repository: rhodist-pilot/naive-ui
source: src/avatar-group/src/AvatarGroup.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 70.97
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - AvatarGroup · naive-ui
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# AvatarGroup

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title AvatarGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["AvatarGroup"]{1.0000, 1.0000, 0.7778, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: max, maxStyle, options, vertical, expandOnHover, size. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 59608 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 135.4 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10193 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: maxStyle, options, size. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NAvatar"] --> c["AvatarGroup · naive-ui"]
  c --> u0["AvatarGroup · naive-ui"]
```

**Components built on AvatarGroup**

- [AvatarGroup · naive-ui](naive-ui-generic-avatargroup-avatargroup.md)

## Similarity

```mermaid
quadrantChart
    title AvatarGroup
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    AvatarGroup · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    AvatarGroup · naive-ui: [0.89, 0.49]
    Avatar · naive-ui: [0.54, 0.33]
    Avatar · antd: [0.47, 0.64]
    Avatar.Group: [0.47, 0.53]
    NzAvatar: [0.43, 0.53]
    NzListItemMetaAvatar: [0.43, 0.45]
    NzListItemMeta: [0.37, 0.48]
    FileUpload.PreviewImage: [0.37, 0.69]
```

The most similar is AvatarGroup · naive-ui. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [AvatarGroup · naive-ui](naive-ui-generic-avatargroup-avatargroup.md) | naive-ui | Vue | 70.3 | Both are groups. Both have an image that can load something and show an image or media, have a group that can show content, and have text that can show content. | — |
| [Avatar · naive-ui](naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | This one is a group and Avatar · naive-ui is text. Only this one has a group that can show content, and has text in a group and room for content in a group. |
| [Avatar · antd](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | This one is a group and Avatar · antd is text. Only this one has a group that can show content, and has text in a group and room for content in a group. Only Avatar · antd has an image that can carry a label. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only Avatar.Group has an image that can carry a label, and has text and room for content. Not found in Avatar.Group: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzAvatar has an image that can carry a label, and has text and room for content. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzListItemMetaAvatar has an image that can carry a label, and has text and room for content. Not found in NzListItemMetaAvatar: what it is for. |
| [NzListItemMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzListItemMeta has a heading that can show content, has an image that can carry a label, and has room for content in a heading. Not found in NzListItemMeta: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one has a group that can show content, has text that can show content, and has text in a group. Only FileUpload.PreviewImage has an image that can carry a label. Not found in FileUpload.PreviewImage: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
