---
name: Avatar
repository: rhodist-pilot/naive-ui
source: src/avatar/src/Avatar.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 60.56
findings:
  - component description
  - deprecation hygiene
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - image name
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - Avatar · antd
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Avatar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Avatar
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Avatar"]{0.5000, 1.0000, 0.7103, 0.2143, 0.0000, 0.5000, 0.7364, 1.0000, 0.6000, 1.0000, 0.6667, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, src, circle, objectFit, round, bordered, onError, fallbackSrc, intersectionObserverOptions, lazy, onLoad, renderPlaceholder, renderFallback, imgProps, color. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Accessibility

- **Image names.** Give every image that carries meaning a text alternative assistive technology can announce, and mark a decorative one as decorative so it is skipped. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 135.4 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 55087 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: color. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: size, objectFit, onError, intersectionObserverOptions, onLoad, renderPlaceholder, renderFallback, imgProps. _Effort: medium._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 33. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 349 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["VResizeObserver"] --> c["Avatar"]
  c --> u0["AvatarGroup"]
```

**Components built on Avatar**

- [AvatarGroup](naive-ui-src-avatar-group-src-avatargroup-avatargroup.md)

## Similarity

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Avatar · naive-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    Avatar · antd: [0.78, 0.82]
    Avatar.Group: [0.61, 0.71]
    AvatarGroup · naive-ui: [0.54, 0.66]
    AvatarGroup · naive-ui: [0.54, 0.67]
    Avatar · acme/react: [0.53, 0.38]
    NzAvatar: [0.53, 0.70]
    NzListItemMetaAvatar: [0.53, 0.63]
    NzListItemMeta: [0.44, 0.65]
```

The most similar is Avatar · antd. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Avatar · antd](../rhodist-pilot-ant-design/antd-avatar.md) | antd | React | 79.5 | Both are text. Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only Avatar · antd has an image that can carry a label. |
| [Avatar.Group](../rhodist-pilot-ant-design/antd-avatar-group.md) | antd | React | 73.0 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | Only Avatar.Group has an image that can carry a label, and has room for content. Not found in Avatar.Group: what it is for. |
| [AvatarGroup · naive-ui](naive-ui-generic-avatargroup-avatargroup.md) | naive-ui | Vue | 70.3 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | This one is text and AvatarGroup · naive-ui is a group. Only AvatarGroup · naive-ui has a group that can show content, and has text in a group and room for content in a group. |
| [AvatarGroup · naive-ui](naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) | naive-ui | Vue | 71.0 | Both have an image that can load something and show an image or media, have text that can show content, and have an image in text. | This one is text and AvatarGroup · naive-ui is a group. Only AvatarGroup · naive-ui has a group that can show content, and has text in a group and room for content in a group. |
| [Avatar · @acme/react](../rhodist-pilot-acme-design-system/acme-react-avatar.md) | @acme/react | React | 53.6 | Both are text. Both can appear only sometimes, have an image that can show an image or media, have text that can show content, and have an image in text. | Only this one has an image that can load something, and has room for content in text. |
| [NzAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzavatar.md) | ng-zorro-antd | Angular | 72.7 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzAvatar has an image that can carry a label, and has room for content. Not found in NzAvatar: what it is for. |
| [NzListItemMetaAvatar](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzListItemMetaAvatar has an image that can carry a label, and has room for content. Not found in NzListItemMetaAvatar: what it is for. |
| [NzListItemMeta](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzlistitemmeta.md) | ng-zorro-antd | Angular | 69.6 | Both can appear only sometimes, have an image that can load something and show an image or media, and have text that can show content. | Only this one has an image in text and room for content in text. Only NzListItemMeta has a heading that can show content, has an image that can carry a label, and has room for content in a heading. Not found in NzListItemMeta: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
