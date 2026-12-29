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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 11 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: className, rootClassName, children, style, prefixCls, maxCount, maxStyle, maxPopoverPlacement, maxPopoverTrigger, max, shape. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 138.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 21.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 447.3 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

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
