---
name: Tab
repository: rhodist-pilot/naive-ui
source: src/tabs/src/Tab.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 66.59
findings:
  - component description
  - composed content
  - edge case coverage
  - error containment
  - few runtime dependencies
  - input documentation
  - loading state handling
  - simple functions
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Tab

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tab
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tab"]{1.0000, 1.0000, 0.2143, 0.0000, 0.5000, 0.8750, 1.0000, 0.5000, 0.3750, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: internalLeftPadded, internalAddable, internalCreatedByPane. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 33.1 KB of code from outside its repository, mostly from css-render, lodash-es, @css-render/plugin-bem. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 17.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `Tab.tsx:3`: Identifier 'Fragment' is imported but never used.

### Impact

```mermaid
flowchart LR
  p0["AddIcon"] --> c["Tab"]
  p1["NBaseClose"] --> c
  p2["NBaseIcon"] --> c
  c --> u0["Tabs"]
```

**Components built on Tab**

- [Tabs](naive-ui-tabs.md)

## Similarity

```mermaid
quadrantChart
    title Tab
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tab: [0.93, 0.50] radius: 8, color: #1a7f37
    SortButton: [0.54, 0.39]
    FloatButton: [0.53, 0.46]
    NotificationEnvironment: [0.52, 0.38]
    Notification: [0.51, 0.42]
    SelectOption: [0.50, 0.41]
    MenuOptionContent: [0.50, 0.58]
    Message: [0.50, 0.37]
    Step: [0.49, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover. Not found in this one: what it is for. |
| [FloatButton](naive-ui-floatbutton.md) | naive-ui | Vue | 64.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only FloatButton has room for content in a button. Not found in this one: what it is for. |
| [NotificationEnvironment](naive-ui-notificationenvironment.md) | naive-ui | Vue | 59.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Only NotificationEnvironment has room for content in text. Not found in either: what it is for. |
| [Notification](naive-ui-notification.md) | naive-ui | Vue | 61.7 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Only Notification has room for content in text. Not found in either: what it is for. |
| [SelectOption](naive-ui-selectoption.md) | naive-ui | Vue | 61.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Not found in either: what it is for. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover. Not found in either: what it is for. |
| [Message](naive-ui-message.md) | naive-ui | Vue | 58.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can react to hover. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
