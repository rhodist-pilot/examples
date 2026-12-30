---
name: BodyRadio
repository: rhodist-pilot/naive-ui
source: src/data-table/src/TableParts/BodyRadio.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 61.39
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - Radio
  - RadioButton
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# BodyRadio

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title BodyRadio
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["BodyRadio"]{1.0000, 0.7333, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: rowKey, onUpdateChecked. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: rowKey, disabled, onUpdateChecked. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 101.7 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 34.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: rowKey, onUpdateChecked. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["NRadio"] --> c["BodyRadio"]
```

## Similarity

```mermaid
quadrantChart
    title BodyRadio
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    BodyRadio: [0.93, 0.50] radius: 8, color: #1a7f37
    Radio: [0.90, 0.63]
    RadioButton: [0.90, 0.65]
    RadioGroupItemBubbleInput: [0.55, 0.70]
    RadioBubbleInput: [0.55, 0.60]
    RadioGroupItemTrigger: [0.53, 0.70]
    NzSegmentedItem: [0.51, 0.59]
    RadioTrigger: [0.49, 0.61]
    NzRadio: [0.49, 0.62]
```

The most similar is Radio. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Radio](naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can hold a value, react to focus, work in a form and be disabled. | — |
| [RadioButton](naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both are radio buttons. Both have a radio button that can hold a value, react to focus, work in a form and be disabled. | — |
| [RadioGroupItemBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitembubbleinput.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one can appear only sometimes, and has a radio button that can react to focus. Only RadioGroupItemBubbleInput has a radio button that can be hidden, be required and take focus. Not found in RadioGroupItemBubbleInput: what it is made of. |
| [RadioBubbleInput](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiobubbleinput.md) | @radix-ui/react-radio-group | React | 67.1 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one can appear only sometimes and show content, and has a radio button that can react to focus. Only RadioBubbleInput has a radio button that can be hidden, be required and take focus. Not found in RadioBubbleInput: what it is made of. |
| [RadioGroupItemTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can hold a value, be disabled, change a value and be on or off. | Only this one has a radio button that can react to focus and work in a form, and has room for content in text. Only RadioGroupItemTrigger has a radio button that can show content and be pressed, and has text that can react to focus. |
| [NzSegmentedItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) | ng-zorro-antd | Angular | 66.8 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one has a radio button that can hold a value, react to focus and change a value. Only NzSegmentedItem can be selected, and has text that can respond to keys and be pressed. |
| [RadioTrigger](../rhodist-pilot-primitives/radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can hold a value, be disabled, change a value and be on or off. | Only this one has a radio button that can react to focus and work in a form, and has a radio button in text. Only RadioTrigger has a radio button that can show content and be pressed. |
| [NzRadio](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzradio.md) | ng-zorro-antd | Angular | 68.8 | Both are radio buttons. Both have a radio button that can work in a form, be disabled and be on or off, and have a radio button in text. | Only this one has a radio button that can hold a value, react to focus and change a value. Only NzRadio can be pressed, has a radio button that can take focus when shown, and has text that can show content. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
