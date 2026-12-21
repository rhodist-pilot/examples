---
name: RadioGroupItemBubbleInput
repository: rhodist-pilot/primitives
source: packages/react/radio-group/src/radio-group.tsx
framework: React
written or installed: written
owner: none
score: 73.33
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - RadioBubbleInput
component version: 1.5.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioGroupItemBubbleInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroupItemBubbleInput
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RadioGroupItemBubbleInput"]{1.0000, 0.8000, 0.0714, 0.8200, 0.5715, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeRadioGroup. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 9 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadioBubbleInput"] --> c["RadioGroupItemBubbleInput"]
```

## Similarity

```mermaid
quadrantChart
    title RadioGroupItemBubbleInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroupItemBubbleInput: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioBubbleInput: [0.91, 0.40]
    RadioRoot: [0.66, 0.59]
    SegmentedControl.Item: [0.64, 0.62]
    BodyRadio: [0.55, 0.30]
    Radio: [0.55, 0.43]
    RadioButton: [0.55, 0.45]
    RadioTrigger: [0.54, 0.41]
    WaRadio: [0.53, 0.58]
```

The most similar is RadioBubbleInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioBubbleInput](radix-ui-react-radio-group-radiobubbleinput.md) | @radix-ui/react-radio-group | React | 67.1 | Both are radio buttons. Both have a radio button that can be hidden, be required, hold a value and work in a form. | Only this one can show content. Not found in either: what it is made of. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both are radio buttons. Both have a radio button that can be hidden, be required, hold a value and work in a form. | Only RadioRoot has a radio button that can be read-only, carry a label and respond to keys. Not found in this one: what it is made of. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can take focus, be pressed, be disabled and change a value. | Only this one has a radio button that can be hidden and be required. Only SegmentedControl.Item can appear only sometimes, has a radio button that can show content, and has text that can show content. Not found in this one: what it is made of. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and take focus. Only BodyRadio can appear only sometimes, and has a radio button that can react to focus. Not found in this one: what it is made of. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and take focus. Only Radio can appear only sometimes, and has a radio button that can react to focus. Not found in this one: what it is made of. |
| [RadioButton](../rhodist-pilot-naive-ui/naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and take focus. Only RadioButton can appear only sometimes, and has a radio button that can react to focus. Not found in this one: what it is made of. |
| [RadioTrigger](radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can hold a value, be pressed, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and work in a form. Only RadioTrigger has a radio button that can show content. Not found in this one: what it is made of. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can take focus, be pressed, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and hold a value. Only WaRadio can appear only sometimes, has a radio button that can show content, and has an icon that can draw a picture. Not found in this one: what it is made of. |
