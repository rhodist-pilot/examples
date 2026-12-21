---
name: Avatar.Group
repository: rhodist-pilot/ant-design
source: components/avatar/AvatarGroup.tsx
framework: React
written or installed: written
owner: none
score: 72.99
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Avatar.Group

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar.Group
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar.Group"]{1.0000, 0.8000, 0.2381, 0.5000, 0.5000, 1.0000, 1.0000, 0.8000, 0.0833, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className, rootClassName, children, style, prefixCls, maxCount, maxStyle, maxPopoverPlacement, maxPopoverTrigger, max, shape. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 138497 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 21221 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 447.3 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Avatar"] --> c["Avatar.Group"]
  p1["AvatarContext.Provider"] --> c
  p2["AvatarContextProvider"] --> c
  p3["Popover"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Avatar.Group
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar.Group: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar · antd: [0.71, 0.61]
    NzAvatar: [0.64, 0.50]
    NzListItemMetaAvatar: [0.64, 0.42]
    Avatar · naive-ui: [0.61, 0.29]
    NzListItemMeta: [0.54, 0.44]
    FileUpload.PreviewImage: [0.54, 0.66]
    NzQrcodeCanvas: [0.53, 0.22]
    WaAvatar: [0.52, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar · antd](antd-avatar.md) | antd | React | 79.5 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzAvatar has an image. Not found in either: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzListItemMetaAvatar has an image. Not found in either: what it is for. |
| [Avatar · naive-ui](../rhodist-pilot-naive-ui/naive-ui-avatar.md) | naive-ui | Vue | 60.6 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only this one has an image that can carry a label, and has room for content. Not found in this one: what it is for. |
| [NzListItemMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both have an image that can load something, show an image or media and carry a label, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzListItemMeta has a heading that can show content, and has room for content in a heading. Not found in either: what it is for. |
| [FileUpload.PreviewImage](../rhodist-pilot-spark-web/spark-ui-components-fileupload-previewimage.md) | @spark-ui/components | React | 82.4 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has an image in text. Only FileUpload.PreviewImage has an image. Not found in either: what it is for. |
| [NzQrcodeCanvas](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzqrcodecanvas.md) | ng-zorro-antd | Angular | 56.1 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has an image in text. Only NzQrcodeCanvas has an image. Not found in this one: what it is for. |
| [WaAvatar](../rhodist-pilot-webawesome/awesome-me-webawesome-waavatar.md) | @awesome.me/webawesome | Lit | 76.5 | Both can appear only sometimes, and have an image that can load something, show an image or media and carry a label. | Only this one has text that can show content, and has an image in text. Only WaAvatar has an image that can show content. Not found in this one: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
