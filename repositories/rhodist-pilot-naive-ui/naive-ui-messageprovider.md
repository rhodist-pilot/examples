---
name: MessageProvider
repository: rhodist-pilot/naive-ui
source: src/message/src/MessageProvider.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.54
findings:
  - component description
  - edge case coverage
  - element access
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

# MessageProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title MessageProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["MessageProvider"]{1.0000, 0.6667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: to, duration, keepAliveOnHover, max, placement, closable, containerClass, containerStyle. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 59011 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10667 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 110.1 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: to, placement, containerStyle. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `MessageProvider.tsx:9`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  p0["MessageEnvironment"] --> c["MessageProvider"]
```

## Similarity

```mermaid
quadrantChart
    title MessageProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    MessageProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    BackTop: [0.49, 0.49]
    Alert: [0.48, 0.52]
    MessageEnvironment: [0.48, 0.50]
    SelectionMenu: [0.45, 0.55]
    Notification: [0.45, 0.40]
    Message: [0.45, 0.36]
    NotificationEnvironment: [0.45, 0.36]
    Circle: [0.45, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form and react to hover. Not found in this one: what it is for. Not found in BackTop: what it is for and what it is made of. |
| [Alert](naive-ui-alert.md) | naive-ui | Vue | 68.5 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can react to hover and appear elsewhere on the page. Not found in either: what it is for. |
| [MessageEnvironment](naive-ui-messageenvironment.md) | naive-ui | Vue | 67.8 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one can appear elsewhere on the page. Not found in either: what it is for. |
| [SelectionMenu](naive-ui-selectionmenu.md) | naive-ui | Vue | 70.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Only SelectionMenu has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form and appear elsewhere on the page. Only Notification has room for content in text. Not found in either: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form and appear elsewhere on the page. Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form and appear elsewhere on the page. Only NotificationEnvironment has room for content in text. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, react to hover and appear elsewhere on the page. Only Circle has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
