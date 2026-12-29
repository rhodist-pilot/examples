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
rhodist version: source-104857db1256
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

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, \_\_scopeRadio, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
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
