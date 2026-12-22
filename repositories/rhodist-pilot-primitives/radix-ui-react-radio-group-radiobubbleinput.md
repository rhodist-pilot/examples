---
name: RadioBubbleInput
repository: rhodist-pilot/primitives
source: packages/react/radio-group/src/radio.tsx
framework: React
written or installed: written
owner: none
score: 67.12
findings:
  - component description
  - composed content
  - edge case coverage
  - few hardcoded values
  - few runtime dependencies
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - spacing tokens
  - state coverage
  - theme compatibility
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components:
  - RadioGroupItemBubbleInput
component version: 1.5.1
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# RadioBubbleInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioBubbleInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioBubbleInput"]{1.0000, 0.2743, 0.8333, 0.0714, 0.8615, 0.5715, 0.9864, 1.0000, 0.0000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: \_\_scopeRadio, onClick. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 9 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 11. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 304 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.input"] --> c["RadioBubbleInput"]
  c --> u0["RadioGroupItemBubbleInput"]
```

**Components built on RadioBubbleInput**

- [RadioGroupItemBubbleInput](radix-ui-react-radio-group-radiogroupitembubbleinput.md)

## Similarity

```mermaid
quadrantChart
    title RadioBubbleInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioBubbleInput: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupItemBubbleInput: [0.91, 0.60]
    RadioRoot: [0.66, 0.69]
    SegmentedControl.Item: [0.64, 0.73]
    BodyRadio: [0.55, 0.40]
    Radio: [0.55, 0.53]
    RadioButton: [0.55, 0.55]
    RadioTrigger: [0.54, 0.52]
    WaRadio: [0.52, 0.68]
```

The most similar is RadioGroupItemBubbleInput. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioGroupItemBubbleInput](radix-ui-react-radio-group-radiogroupitembubbleinput.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can be hidden, be required, hold a value and work in a form. | Only RadioGroupItemBubbleInput can show content. Not found in either: what it is made of. |
| [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) | @base-ui/react | React | 78.7 | Both are radio buttons. Both have a radio button that can be hidden, be required, hold a value and work in a form. | Only RadioRoot has a radio button that can be read-only, carry a label and respond to keys. Not found in this one: what it is made of. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can take focus, be pressed, be disabled and change a value. | Only this one has a radio button that can be hidden and be required. Only SegmentedControl.Item can appear only sometimes, has a radio button that can show content, and has text that can show content. Not found in this one: what it is made of. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and take focus. Only BodyRadio can appear only sometimes and show content, and has a radio button that can react to focus. Not found in this one: what it is made of. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and take focus. Only Radio can appear only sometimes and show content, and has a radio button that can react to focus. Not found in this one: what it is made of. |
| [RadioButton](../rhodist-pilot-naive-ui/naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both are radio buttons. Both have a radio button that can hold a value, work in a form, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and take focus. Only RadioButton can appear only sometimes and show content, and has a radio button that can react to focus. Not found in this one: what it is made of. |
| [RadioTrigger](radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can hold a value, be pressed, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and work in a form. Only RadioTrigger has a radio button that can show content. Not found in this one: what it is made of. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can take focus, be pressed, be disabled and change a value. | Only this one has a radio button that can be hidden, be required and hold a value. Only WaRadio can appear only sometimes, has a radio button that can show content, and has an icon that can draw a picture. Not found in this one: what it is made of. |
