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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: size, src, circle, objectFit, round, bordered, onError, fallbackSrc, intersectionObserverOptions, lazy, onLoad, renderPlaceholder, renderFallback, imgProps, color. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Accessibility

- **Image names.** Some images have no name for screen readers to announce. Describe every meaningful image in text, and mark decorative ones as decorative. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 135.4 KB of code from outside its repository, mostly from lodash-es, @juggle/resize-observer, seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 55.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Versioning & Stability

- **Retired inputs.** Inputs being retired without saying so, or without naming what to use instead: color. Mark each one as deprecated and name its replacement. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: size, objectFit, onError, intersectionObserverOptions, onLoad, renderPlaceholder, renderFallback, imgProps. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 33 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 349 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
