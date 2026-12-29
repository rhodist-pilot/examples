---
name: Tag
repository: rhodist-pilot/naive-ui
source: src/tag/src/Tag.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.17
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input documentation
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Tag

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tag
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tag"]{1.0000, 0.7029, 0.2143, 0.0000, 0.5000, 0.8422, 1.0000, 1.0000, 1.0000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: bordered, checked, checkable, strong, triggerClickOnClose, onClose, onMouseenter, onMouseleave, onUpdate:checked, onUpdateChecked, internalCloseFocusable, internalCloseIsButtonTag, onCheckedChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 111.1 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 41.4 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: bordered, onClose, onMouseenter, onMouseleave, onUpdate:checked, onUpdateChecked, onCheckedChange. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 328 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NBaseClose"] --> c["Tag"]
  c --> u0["DynamicTags"]
  c --> u1["Selection"]
```

**Components built on Tag**

- [DynamicTags](naive-ui-dynamictags.md)
- [Selection](naive-ui-selection.md)

## Similarity

```mermaid
quadrantChart
    title Tag
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tag: [0.93, 0.50] radius: 8, color: #1a7f37
    Notification: [0.60, 0.41]
    NotificationEnvironment: [0.59, 0.37]
    Empty: [0.58, 0.50]
    Result: [0.58, 0.51]
    FloatButton: [0.58, 0.45]
    Icon: [0.56, 0.49]
    Message: [0.53, 0.36]
    Close: [0.50, 0.61]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover. Not found in either: what it is for. |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Not found in this one: what it is for. |
| [Icon](naive-ui-icon.md) | naive-ui | Vue | 66.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover and appear only sometimes. Not found in either: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in text. Not found in either: what it is for. |
| [Close](naive-ui-close.md) | naive-ui | Vue | 73.5 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover and appear only sometimes, and has room for content in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
