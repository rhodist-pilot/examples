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
rhodist version: source-28849daf2d67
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

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Internationalization

- **Text overflow.** Add overflow handling to text elements. Translated text is frequently longer than the original and will otherwise break the layout. _Effort: medium._
- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Design Token Compliance

- **Token resolution safety.** 17 token references are resolved by name while the component runs and have nothing to fall back on. Give them a fallback value, or reference the token through something the build resolves, so a renamed token cannot silently render the wrong thing. _Effort: small._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Hardcoded values.** Reduce the total hardcoded style values (2 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 0.4 KB of code from outside its repository, most of it from clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
