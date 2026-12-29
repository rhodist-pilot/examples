---
name: RadioGroupItemTrigger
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
very similar components: none
component version: 1.5.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# RadioGroupItemTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioGroupItemTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["RadioGroupItemTrigger"]{1.0000, 0.8000, 0.0714, 0.8200, 0.5715, 1.0000, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeRadioGroup. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 9 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["RadioTrigger"] --> c["RadioGroupItemTrigger"]
  p1["RovingFocusGroup.Item"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RadioGroupItemTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioGroupItemTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioTrigger: [0.56, 0.41]
    BodyRadio: [0.53, 0.30]
    Radio: [0.53, 0.43]
    RadioButton: [0.53, 0.45]
    SegmentedControl.Item: [0.52, 0.62]
    NzSegmentedItem: [0.50, 0.39]
    RadioGroupItem: [0.49, 0.45]
    WaRadio: [0.48, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [RadioTrigger](radix-ui-react-radio-group-radiotrigger.md) | @radix-ui/react-radio-group | React | 68.2 | Both are radio buttons. Both have a radio button that can hold a value, show content, be pressed and be disabled. | Only this one has text that can react to focus, respond to keys and take focus. Only RadioTrigger has a radio button. |
| [BodyRadio](../rhodist-pilot-naive-ui/naive-ui-bodyradio.md) | naive-ui | Vue | 61.4 | Both are radio buttons. Both have a radio button that can hold a value, be disabled, change a value and be on or off. | Only this one has a radio button that can show content and be pressed, and has text that can react to focus. Only BodyRadio has a radio button that can react to focus and work in a form, and has room for content in text. |
| [Radio](../rhodist-pilot-naive-ui/naive-ui-radio.md) | naive-ui | Vue | 69.1 | Both are radio buttons. Both have a radio button that can hold a value, be disabled, change a value and be on or off. | Only this one has a radio button that can show content and be pressed, and has text that can react to focus. Only Radio has a radio button that can react to focus and work in a form, and has room for content in text. |
| [RadioButton](../rhodist-pilot-naive-ui/naive-ui-radiobutton.md) | naive-ui | Vue | 70.2 | Both are radio buttons. Both have a radio button that can hold a value, be disabled, change a value and be on or off. | Only this one has a radio button that can show content and be pressed, and has text that can react to focus. Only RadioButton has a radio button that can react to focus and work in a form, and has room for content in text. |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has text that can react to focus, respond to keys and take focus. Only SegmentedControl.Item can work in a form and be hidden, and has a radio button that can take focus. |
| [NzSegmentedItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) | ng-zorro-antd | Angular | 66.8 | Both are radio buttons. Both have a radio button that can be disabled and be on or off, and have text that can respond to keys and be pressed. | Only this one has a radio button that can hold a value, be pressed and change a value. Only NzSegmentedItem can be selected, has a radio button that can work in a form, and has room for content in text. |
| [RadioGroupItem](../rhodist-pilot-bits-ui/bits-ui-radiogroupitem.md) | bits-ui | Svelte | 70.1 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has a radio button that can hold a value, and has text that can react to focus and respond to keys. Only RadioGroupItem has a radio button that can respond to keys, react to focus and take focus. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has a radio button that can hold a value, and has text that can react to focus and respond to keys. Only WaRadio has a radio button that can take focus, and has room for content in a radio button and text in a radio button. |
