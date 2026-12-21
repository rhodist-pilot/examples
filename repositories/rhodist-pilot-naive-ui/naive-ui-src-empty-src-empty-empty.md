---
name: Empty
repository: rhodist-pilot/naive-ui
source: src/empty/src/Empty.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.94
findings:
  - boolean input hygiene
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
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Empty

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Empty
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Empty"]{1.0000, 0.6667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.8000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: description, showDescription, showIcon, size, renderIcon. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 115.2 KB of code from outside its repository, most of it from lodash-es, seemly, date-fns. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 26713 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6051 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: showDescription / showIcon. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: size, renderIcon. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseIcon"] --> c["Empty"]
  c --> u0["Body"]
  c --> u1["CascaderMenu"]
  c --> u2["SelectMenu"]
  c --> u3["ThemeEditor"]
  c --> u4["TransferList · naive-ui"]
  c --> u5["TransferList · naive-ui"]
  c --> u6["Tree"]
```

**Components built on Empty**

- [Body](naive-ui-body.md)
- [CascaderMenu](naive-ui-cascadermenu.md)
- [SelectMenu](naive-ui-selectmenu.md)
- [ThemeEditor](naive-ui-themeeditor.md)
- [TransferList · naive-ui](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md)
- [TransferList · naive-ui](naive-ui-src-transfer-src-transferlist-transferlist.md)
- [Tree](naive-ui-tree.md)

## Similarity

```mermaid
quadrantChart
    title Empty
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Empty: [0.93, 0.50] radius: 8, color: #1a7f37
    Result: [0.72, 0.51]
    Icon: [0.67, 0.49]
    Circle: [0.64, 0.55]
    Close: [0.63, 0.61]
    Clear: [0.62, 0.54]
    Line: [0.62, 0.53]
    Notification: [0.60, 0.41]
    NotificationEnvironment: [0.59, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Only Circle has an icon that can draw a picture. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear only sometimes, and has room for content in text and room for content. Not found in either: what it is for. |
| [Clear](naive-ui-clear.md) | naive-ui | Vue | 69.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text and text. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Notification can react to hover. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only NotificationEnvironment can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
