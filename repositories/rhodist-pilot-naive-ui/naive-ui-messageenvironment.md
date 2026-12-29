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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: duration, onAfterLeave, onLeave, internalKey, onInternalAfterLeave, onHide, onAfterHide. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 109.5 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 54.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onInternalAfterLeave. Add a type to each one. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
