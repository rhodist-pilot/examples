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
rhodist version: source-28849daf2d67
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

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'rowKey', 'onUpdateChecked', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: rowKey, disabled, onUpdateChecked. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 101.7 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 34648 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: rowKey, onUpdateChecked. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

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
