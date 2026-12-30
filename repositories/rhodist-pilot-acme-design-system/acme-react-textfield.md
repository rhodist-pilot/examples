---
name: TextField
repository: rhodist-pilot/acme-design-system
source: src/TextField/TextField.tsx
framework: React
written or installed: written
owner: none
score: 85.14
findings:
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few hardcoded values
  - form field name
  - form integration
  - input defaults
  - spacing tokens
  - style overrides
  - text overflow handling
  - theme compatibility
  - token resolution safety
  - translatable text
  - visual regression baseline
very similar components: none
component version: 2.4.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# TextField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TextField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["TextField"]{0.8400, 0.7994, 0.7625, 1.0000, 0.8000, 1.0000, 1.0000, 1.0000, 0.6667, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Long text, such as a translation, may be cut off or break the layout. Let text wrap, shorten or scroll when it doesn't fit. _Effort: medium._
- **Translatable text.** The component has 1 piece of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Design Token Compliance

- **Token fallbacks.** The styles have 17 design token references with no fallback, so a renamed or removed token could show the wrong style. Add a fallback value for each one, or use references the build checks. _Effort: small._
- **Spacing tokens.** Some spacing is hardcoded, so it won't change with the design system. Use design tokens for margins, padding and gaps. _Effort: small._
- **Theme support.** Some styles stay the same in every theme. Take them from the theme instead of fixed values. _Effort: medium._
- **Hardcoded values.** The styles contain 2 hardcoded values, which won't change with the design system. Use design tokens instead. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Performance

- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TextField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TextField: [0.93, 0.50] radius: 8, color: #1a7f37
    Field: [0.54, 0.56]
    Input: [0.54, 0.43]
    Textarea: [0.49, 0.43]
    Combobox.Input: [0.47, 0.41]
    FormControl: [0.45, 0.34]
    WaTextarea: [0.44, 0.30]
    InputForm: [0.42, 0.49]
    DateInputTextField: [0.41, 0.32]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Field](../rhodist-pilot-known-components/fixture-feature-lit-base-class-field.md) | @fixture/feature-lit-base-class | Lit | 88.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, be disabled and change a value. | Only this one has an alert that can show content, has a text field that can be required, and has text that can be hidden. Only Field has a text field that can react to focus and show a hint, and has room for content. |
| [Input](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can be required, carry a description, be marked invalid and be disabled. | Only this one has an alert that can show content, and has text that can be hidden and show content. Only Input has a text field that can work in a form, respond to keys and be read-only. |
| [Textarea](../rhodist-pilot-spark-web/spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both are text fields. Both have a text field that can be required, carry a description, be marked invalid and be disabled. | Only this one has an alert that can show content, and has text that can be hidden and show content. Only Textarea has a text field that can work in a form, show content and set how many lines it shows. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, be disabled and change a value. | Only this one has an alert that can show content, has a text field that can be required, and has text that can be hidden. Only Combobox.Input has a text field that can be pressed, carry a label and respond to keys. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field that can carry a description, be marked invalid, change a value and hold a value. | Only this one has an alert that can show content, and has a text field that can be required and be disabled. Only FormControl has a text field that can carry a label and work in a form. |
| [WaTextarea](../rhodist-pilot-webawesome/awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both are text fields. Both have a text field that can be required, carry a description, be disabled and change a value. | Only this one has a text field that can be marked invalid. Only WaTextarea has a text field that can carry a label, work in a form and ask for a kind of keyboard. |
| [InputForm](../rhodist-pilot-spark-android/spark-inputform.md) | spark | Jetpack Compose | 84.7 | Both are text fields. Both have a text field that can be disabled, change a value and hold a value, and have text that can show content. | Only this one has an alert that can show content, and has a text field that can be required and carry a description. Only InputForm can be pressed, and has an image that can show an image or media and carry a label. |
| [DateInputTextField](../compose-material3/material3-dateinputtextfield.md) | material3 | Jetpack Compose | 74.1 | Both are text fields. Both have a text field that can carry a description, be marked invalid, change a value and hold a value. | Only this one has an alert that can show content, and has a text field that can be required and be disabled. Only DateInputTextField has a text field that can ask for a kind of keyboard, show content and set how many lines it shows. |
