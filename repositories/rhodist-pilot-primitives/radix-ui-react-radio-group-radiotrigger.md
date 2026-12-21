---
name: RadioTrigger
repository: rhodist-pilot/primitives
source: packages/react/radio-group/src/radio.tsx
framework: React
written or installed: written
owner: none
score: 68.2
findings:
  - component description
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
very similar components: none
component version: 1.5.1
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# RadioTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RadioTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["RadioTrigger"]{1.0000, 0.2743, 0.8333, 0.0714, 0.8615, 0.5715, 0.9864, 1.0000, 0.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, \_\_scopeRadio, onClick. _Effort: small._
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
  p0["Primitive.button"] --> c["RadioTrigger"]
  c --> u0["RadioGroupItemTrigger"]
```

**Components built on RadioTrigger**

- [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md)

## Similarity

```mermaid
quadrantChart
    title RadioTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RadioTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    SegmentedControl.Item: [0.63, 0.71]
    RadioButton: [0.63, 0.85]
    SparkRadioButton: [0.63, 0.70]
    Standalone: [0.63, 0.85]
    WaRadio: [0.61, 0.66]
    RadioButtonLabelled: [0.57, 0.79]
    RadioGroupOption: [0.57, 0.68]
    RadioGroupItemTrigger: [0.56, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SegmentedControl.Item](../rhodist-pilot-spark-web/spark-ui-components-segmentedcontrol-item.md) | @spark-ui/components | React | 80.7 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only SegmentedControl.Item can work in a form, has a radio button that can take focus, and has text that can show content. |
| [RadioButton](../rhodist-pilot-spark-android/spark-radiobutton.md) | spark | Jetpack Compose | 89.3 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can hold a value and show content. Only RadioButton has a radio button that can be selected. |
| [SparkRadioButton](../rhodist-pilot-spark-android/spark-sparkradiobutton.md) | spark | Jetpack Compose | 80.3 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can hold a value and show content. Only SparkRadioButton has a radio button that can be selected. |
| [Standalone](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) | spark | Jetpack Compose | 89.0 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can hold a value and show content. Only Standalone has a radio button that can be selected. |
| [WaRadio](../rhodist-pilot-webawesome/awesome-me-webawesome-waradio.md) | @awesome.me/webawesome | Lit | 78.0 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has a radio button that can hold a value. Only WaRadio has a radio button that can take focus, and has room for content in a radio button and text in a radio button. |
| [RadioButtonLabelled](../rhodist-pilot-spark-android/spark-radiobuttonlabelled.md) | spark | Jetpack Compose | 85.6 | Both are radio buttons. Both have a radio button that can be pressed, be disabled, change a value and be on or off. | Only this one has a radio button that can hold a value. Only RadioButtonLabelled has a radio button that can be marked invalid and be selected, and has room for content. |
| [RadioGroupOption](../rhodist-pilot-headlessui/headlessui-vue-radiogroupoption.md) | @headlessui/vue | Vue | 79.1 | Both are radio buttons. Both have a radio button that can show content, be pressed, be disabled and change a value. | Only this one has a radio button that can hold a value. Only RadioGroupOption has a radio button that can carry a description, carry a label and react to focus. |
| [RadioGroupItemTrigger](radix-ui-react-radio-group-radiogroupitemtrigger.md) | @radix-ui/react-radio-group | React | 73.3 | Both are radio buttons. Both have a radio button that can hold a value, show content, be pressed and be disabled. | Only this one has a radio button. Only RadioGroupItemTrigger has text that can react to focus, respond to keys and take focus. |
