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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeRadio, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Design Token Compliance

- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 1 hardcoded value, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 304 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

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
