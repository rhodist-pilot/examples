---
name: FloatButton
repository: rhodist-pilot/naive-ui
source: src/float-button/src/FloatButton.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.31
findings:
  - component description
  - composed content
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# FloatButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["FloatButton"]{0.7600, 1.0000, 0.5666, 0.2143, 0.0000, 0.5000, 0.9000, 1.0000, 0.6154, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: width, height, left, right, top, bottom, shape, position, type, menuTrigger, showMenu, onUpdateShowMenu, onUpdate:showMenu. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 122.2 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 34329 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: width, height, left, right, top, bottom, shape, position, type, menuTrigger, onUpdateShowMenu, onUpdate:showMenu. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 13 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 18. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CloseIcon"] --> c["FloatButton"]
  p1["NBaseIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title FloatButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatButton: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag: [0.58, 0.55]
    NotificationEnvironment: [0.56, 0.42]
    Notification: [0.55, 0.46]
    Message: [0.54, 0.41]
    Tab: [0.53, 0.54]
    SelectOption: [0.52, 0.45]
    MessageEnvironment: [0.47, 0.56]
    BackTop: [0.47, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Tag](naive-ui-tag.md) | naive-ui | Vue | 67.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only Tag has room for content in text. Not found in Tag: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has a button that can be pressed. Only NotificationEnvironment has room for content in text. Not found in NotificationEnvironment: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has a button that can be pressed, and has room for content in a button. Only Notification has room for content in text. Not found in Notification: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has a button that can be pressed, and has room for content in a button. Not found in Message: what it is for. |
| [Tab](naive-ui-tab.md) | naive-ui | Vue | 66.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in a button. Only Tab has an icon that can draw a picture, and has an icon in text. Not found in Tab: what it is for. |
| [SelectOption](naive-ui-selectoption.md) | naive-ui | Vue | 61.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has room for content in a button. Only SelectOption has an icon that can draw a picture, and has an icon in text. Not found in SelectOption: what it is for. |
| [MessageEnvironment](naive-ui-messageenvironment.md) | naive-ui | Vue | 67.8 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has a button that can be pressed, and has room for content in a button. Only MessageEnvironment can work in a form. Not found in MessageEnvironment: what it is for. |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has a button that can react to hover. Only BackTop can appear elsewhere on the page. Not found in BackTop: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
