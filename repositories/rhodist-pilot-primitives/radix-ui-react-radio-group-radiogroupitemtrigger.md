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
rhodist version: source-42e1f44fabbe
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
