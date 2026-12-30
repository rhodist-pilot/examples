---
name: FocusDetector
repository: rhodist-pilot/naive-ui
source: src/_internal/focus-detector/src/FocusDetector.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 64.15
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
rhodist version: source-253f0ffe9790
---

# FocusDetector

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FocusDetector
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["FocusDetector"]{1.0000, 0.6000, 0.0714, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: onFocus, onBlur. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: onFocus, onBlur. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `FocusDetector.tsx:13`: `tabIndex` should only be declared on interactive elements.

### Impact

```mermaid
flowchart LR
  c["FocusDetector"] --> u0["CascaderMenu"]
  c --> u1["Date"]
  c --> u2["Daterange"]
  c --> u3["Datetime"]
  c --> u4["Datetimerange"]
  c --> u5["Month"]
  c --> u6["Monthrange"]
  c --> u7["Panel"]
  c --> u8["SelectMenu"]
  c --> u9["TreeSelect"]
```

**Components built on FocusDetector**

- [CascaderMenu](naive-ui-cascadermenu.md)
- [Date](naive-ui-date.md)
- [Daterange](naive-ui-daterange.md)
- [Datetime](naive-ui-datetime.md)
- [Datetimerange](naive-ui-datetimerange.md)
- [Month](naive-ui-month.md)
- [Monthrange](naive-ui-monthrange.md)
- [Panel](naive-ui-panel.md)
- [SelectMenu](naive-ui-selectmenu.md)
- [TreeSelect](naive-ui-treeselect.md)

## Similarity

```mermaid
quadrantChart
    title FocusDetector
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FocusDetector: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusTrap · vueuc: [0.19, 0.72]
    RovingFocusGroup: [0.19, 0.35]
    FocusSentinel: [0.19, 0.50]
    FocusTrap · headlessui/react: [0.19, 0.77]
    PopoverButton · headlessui/react: [0.19, 0.71]
    TabGroup: [0.19, 0.76]
    PopoverButton · headlessui/vue: [0.18, 0.76]
    RadioGroup: [0.16, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusTrap · vueuc](../vueuc/vueuc-focustrap.md) | vueuc | Vue | 77.2 | Both can react to focus and take focus. | Only FocusTrap · vueuc can be hidden and appear only sometimes. Not found in either: what it is for. |
| [RovingFocusGroup](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroup.md) | @radix-ui/react-roving-focus | React | 55.2 | Both can react to focus and take focus. | Only RovingFocusGroup can be pressed and show content. Not found in either: what it is for. |
| [FocusSentinel](../rhodist-pilot-headlessui/headlessui-react-focussentinel.md) | @headlessui/react | React | 64.3 | Both can react to focus. | Only this one can take focus. Only FocusSentinel can appear only sometimes. Not found in this one: what it is for. |
| [FocusTrap · @headlessui/react](../rhodist-pilot-headlessui/headlessui-react-focustrap.md) | @headlessui/react | React | 80.6 | Both can react to focus. | Only this one can take focus. Only FocusTrap · @headlessui/react can appear only sometimes. Not found in either: what it is for. |
| [PopoverButton · @headlessui/react](../rhodist-pilot-headlessui/headlessui-react-popoverbutton.md) | @headlessui/react | React | 77.0 | Both can react to focus. | Only this one can take focus. Only PopoverButton · @headlessui/react can appear only sometimes. Not found in this one: what it is for. |
| [TabGroup](../rhodist-pilot-headlessui/headlessui-react-tabgroup.md) | @headlessui/react | React | 80.0 | Both can react to focus. | Only this one can take focus. Only TabGroup can appear only sometimes and show content. Not found in this one: what it is for. |
| [PopoverButton · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-popoverbutton.md) | @headlessui/vue | Vue | 79.9 | Both can react to focus. | Only this one can take focus. Only PopoverButton · @headlessui/vue can be hidden, appear only sometimes and show content. Not found in this one: what it is for. Not found in PopoverButton · @headlessui/vue: what it is made of. |
| [RadioGroup](naive-ui-radiogroup.md) | naive-ui | Vue | 64.6 | Both can react to focus. | Only this one can take focus. Only RadioGroup can show content. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
