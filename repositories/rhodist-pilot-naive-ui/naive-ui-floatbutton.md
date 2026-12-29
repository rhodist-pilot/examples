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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: width, height, left, right, top, bottom, shape, position, type, menuTrigger, showMenu, onUpdateShowMenu, onUpdate:showMenu. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 122.2 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 34.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: width, height, left, right, top, bottom, shape, position, type, menuTrigger, onUpdateShowMenu, onUpdate:showMenu. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 18 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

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
