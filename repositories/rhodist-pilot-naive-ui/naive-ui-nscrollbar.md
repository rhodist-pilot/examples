---
name: NScrollbar
repository: rhodist-pilot/naive-ui
source: src/scrollbar/src/Scrollbar.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 62.69
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - migration tooling
  - null tolerance
  - semver compliance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NScrollbar

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NScrollbar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NScrollbar"]{1.0000, 0.7064, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.7143, 0.7500, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: trigger, xScrollable, onScroll, contentClass, contentStyle, yPlacement, xPlacement. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Versioning & Stability

- **Migration tooling.** Provide automated migration tooling — a codemod or transform — so consumers can update mechanically rather than by hand. _Effort: medium._
- **Semantic versioning.** Follow semantic versioning: input 'size' was removed shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 139.8 KB of code from outside its repository, most of it from lodash-es, @juggle/resize-observer, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 48107 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: trigger, onScroll, contentStyle, yPlacement, xPlacement. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NScrollbar · naive-ui"] --> c["NScrollbar · naive-ui"]
```

## Similarity

```mermaid
quadrantChart
    title NScrollbar
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NScrollbar: [0.93, 0.50] radius: 8, color: #1a7f37
    BaseAnchor: [0.31, 0.56]
    InfiniteScroll: [0.31, 0.55]
    NotificationContainer: [0.31, 0.51]
    Scrollbar: [0.31, 0.47]
    XScrollbar: [0.31, 0.47]
    VirtualList: [0.31, 0.57]
    Log: [0.26, 0.56]
    DropdownMenu: [0.26, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BaseAnchor](naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [InfiniteScroll](naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [NotificationContainer](naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [Scrollbar](naive-ui-scrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [XScrollbar](naive-ui-xscrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [VirtualList](naive-ui-virtuallist.md) | naive-ui | Vue | 67.2 | Both can scroll, react to hover, be hidden and be pressed. | Not found in either: what it is for. |
| [Log](naive-ui-log.md) | naive-ui | Vue | 66.2 | Both can scroll, react to hover, be hidden and be pressed. | Only Log has an image that can carry a label, and has an icon that can draw a picture. Not found in either: what it is for. |
| [DropdownMenu](naive-ui-dropdownmenu.md) | naive-ui | Vue | 69.2 | Both can scroll, react to hover, be hidden and be pressed. | Only DropdownMenu can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
