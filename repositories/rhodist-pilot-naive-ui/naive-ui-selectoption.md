---
name: SelectOption
repository: rhodist-pilot/naive-ui
source: src/_internal/select-menu/src/SelectOption.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.4
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectOption
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["SelectOption"]{1.0000, 0.7500, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNode. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, tmNode. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 20.9 KB of code from outside its repository, mostly from css-render, @css-render/plugin-bem, @emotion/hash. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tmNode. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["CheckmarkIcon"] --> c["SelectOption"]
  p1["NBaseIcon"] --> c
  c --> u0["SelectMenu"]
```

**Components built on SelectOption**

- [SelectMenu](naive-ui-selectmenu.md)

## Similarity

```mermaid
quadrantChart
    title SelectOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectOption: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatButton: [0.52, 0.55]
    Tab: [0.50, 0.59]
    NotificationEnvironment: [0.50, 0.47]
    Notification: [0.50, 0.51]
    SortButton: [0.49, 0.48]
    Message: [0.49, 0.46]
    Tag: [0.48, 0.60]
    SelectionMenu: [0.47, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only FloatButton has room for content in a button. Not found in this one: what it is for. |
| [Tab](naive-ui-tab.md) | naive-ui | Vue | 66.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Only NotificationEnvironment has room for content in text. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only Notification has room for content in text. Not found in either: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover. Not found in this one: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Tag](naive-ui-tag.md) | naive-ui | Vue | 67.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only Tag has room for content in text. Not found in either: what it is for. |
| [SelectionMenu](naive-ui-selectionmenu.md) | naive-ui | Vue | 70.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only SelectionMenu can appear elsewhere on the page. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
