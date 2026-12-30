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
rhodist version: source-253f0ffe9790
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: max, maxStyle, options, vertical, expandOnHover, size. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 59.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 135.4 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: maxStyle, options, size. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
    Avatar.Group: [0.47, 0.55]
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
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.9 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only Avatar.Group has an image that can carry a label, and has text and room for content. Not found in Avatar.Group: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzAvatar has an image that can carry a label, and has text and room for content. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzListItemMetaAvatar has an image that can carry a label, and has text and room for content. Not found in NzListItemMetaAvatar: what it is for. |
| [NzListItemMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has a group that can show content, and has text in a group and room for content in a group. Only NzListItemMeta has a heading that can show content, has an image that can carry a label, and has room for content in a heading. Not found in NzListItemMeta: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something and show an image or media. | Only this one has a group that can show content, has text that can show content, and has text in a group. Only FileUpload.PreviewImage has an image that can carry a label. Not found in FileUpload.PreviewImage: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
