---
name: Close
repository: rhodist-pilot/naive-ui
source: src/_internal/close/src/Close.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 73.5
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Close

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Close
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Close"]{1.0000, 1.0000, 0.9592, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: isButtonTag, clsPrefix, disabled, focusable, round, onClick, absolute. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 33.1 KB of code from outside its repository, most of it from css-render, lodash-es, @css-render/plugin-bem. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: onClick. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CloseIcon"] --> c["Close"]
  p1["NBaseIcon"] --> c
  c --> u0["Alert"]
  c --> u1["Card"]
  c --> u2["DrawerContent"]
  c --> u3["Message"]
  c --> u4["NDialog"]
  c --> u5["Notification"]
  c --> u6["Tab"]
  c --> u7["Tag"]
  c --> u8["TransferListItem"]
```

**Components built on Close**

- [Alert](naive-ui-alert.md)
- [Card](naive-ui-card.md)
- [DrawerContent](naive-ui-drawercontent.md)
- [Message](naive-ui-message.md)
- [NDialog](naive-ui-ndialog.md)
- [Notification](naive-ui-notification.md)
- [Tab](naive-ui-tab.md)
- [Tag](naive-ui-tag.md)
- [TransferListItem](naive-ui-src-transfer-src-transferlistitem-transferlistitem.md)

## Similarity

```mermaid
quadrantChart
    title Close
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Close: [0.93, 0.50] radius: 8, color: #1a7f37
    Icon: [0.66, 0.38]
    Empty: [0.63, 0.39]
    Result: [0.63, 0.40]
    Circle: [0.61, 0.45]
    SortButton: [0.57, 0.28]
    Line: [0.57, 0.43]
    BackTop: [0.56, 0.39]
    Clear: [0.56, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Icon has room for content in text. Not found in either: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Empty can appear only sometimes, and has room for content in text and room for content. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Result can appear only sometimes, and has room for content in text and room for content. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Circle can appear only sometimes, has an icon that can draw a picture, and has room for content. Not found in either: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only SortButton can appear only sometimes, and has an icon in text. Not found in this one: what it is for. |
| [Line](naive-ui-line.md) | naive-ui | Vue | 69.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has text. Only Line can appear only sometimes, and has room for content. Not found in either: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only BackTop can appear elsewhere on the page and appear only sometimes. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [Clear](naive-ui-clear.md) | naive-ui | Vue | 69.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Clear can appear only sometimes, and has room for content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
