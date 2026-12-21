---
name: MessageEnvironment
repository: rhodist-pilot/naive-ui
source: src/message/src/MessageEnvironment.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.83
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - simple functions
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# MessageEnvironment

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MessageEnvironment
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["MessageEnvironment"]{1.0000, 0.9524, 0.2143, 0.0000, 0.5000, 0.9875, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: duration, onAfterLeave, onLeave, internalKey, onInternalAfterLeave, onHide, onAfterHide. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 109.5 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 54740 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: onInternalAfterLeave. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NFadeInExpandTransition"] --> c["MessageEnvironment"]
  p1["NMessage"] --> c
  c --> u0["MessageProvider"]
```

**Components built on MessageEnvironment**

- [MessageProvider](naive-ui-messageprovider.md)

## Similarity

```mermaid
quadrantChart
    title MessageEnvironment
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MessageEnvironment: [0.93, 0.50] radius: 8, color: #1a7f37
    Alert: [0.49, 0.51]
    Notification: [0.48, 0.40]
    MessageProvider: [0.48, 0.50]
    NotificationEnvironment: [0.48, 0.36]
    Message: [0.48, 0.35]
    FloatButton: [0.47, 0.44]
    Tag: [0.47, 0.49]
    Close: [0.45, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Alert](naive-ui-alert.md) | naive-ui | Vue | 68.5 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can react to hover. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Only Notification has room for content in text. Not found in either: what it is for. |
| [MessageProvider](naive-ui-messageprovider.md) | naive-ui | Vue | 67.5 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only MessageProvider can appear elsewhere on the page. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Only NotificationEnvironment has room for content in text. Not found in either: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Not found in either: what it is for. |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Only FloatButton has a button that can be pressed, and has room for content in a button. Not found in this one: what it is for. |
| [Tag](naive-ui-tag.md) | naive-ui | Vue | 67.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Only Tag has room for content in text. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, react to hover and appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
