---
name: A11yFormField
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/FormField.tsx
framework: React
written or installed: written
owner: none
score: 55.18
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yFormField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yFormField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yFormField"]{0.7500, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 6 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 10.4 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FormField"] --> c["A11yFormField"]
  p1["FormField.Control"] --> c
  p2["FormField.Description"] --> c
  p3["FormField.ErrorMessage"] --> c
  p4["FormField.HelperMessage"] --> c
  p5["FormField.Label"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yFormField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yFormField: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yTextarea: [0.48, 0.62]
    A11YLabel: [0.38, 0.81]
    A11yInput: [0.38, 0.57]
    A11yDialog: [0.32, 0.57]
    A11yStepper: [0.29, 0.62]
    A11yCheckbox: [0.28, 0.49]
    A11yKbd: [0.28, 0.49]
    A11yTag: [0.28, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both have a text field that can work in a form, be required and carry a description, and have text that can show content. | Only A11yTextarea has a text field that can be marked invalid, show content and set how many lines it shows. |
| [A11YLabel](../rhodist-pilot-spark-ios/spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both are regions. Both can show content, have a text field that can be required, and have a text field in a region and a region. | Only this one has a text field that can work in a form and carry a description, and has text that can show content. Only A11YLabel can be hidden, and has a text field that can show a hint. |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both have a text field that can work in a form, be required and carry a description, and have text that can show content. | Only A11yInput has a text field that can be marked invalid and respond to keys, and has a button that can announce changes. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both have a text field that can work in a form, be required and carry a description, and have text that can show content. | Only A11yDialog has text that can control another part, has a text field that can be marked invalid, and has a dialog that can show content. |
| [A11yStepper](spark-a11ystepper.md) | spark | React | 62.5 | Both are regions. Both can work in a form, have a text field that can be required, and have a text field in a region and a region. | Only this one has a text field that can work in a form and carry a description, and has text that can show content. Only A11yStepper has a number field that can be hidden, react to focus and take focus. |
| [A11yCheckbox](spark-a11ycheckbox.md) | spark | React | 54.6 | Both are regions. Both can carry a description, have text that can show content, and have text in a region and a region. | Only this one has a text field that can work in a form, be required and carry a description. Only A11yCheckbox has a group that can carry a description, carry a label and show content. |
| [A11yKbd](spark-a11ykbd.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one has a text field that can work in a form, be required and carry a description. |
| [A11yTag](spark-a11ytag.md) | spark | React | 54.6 | Both are regions. Both have text that can show content, and have text in a region and a region. | Only this one has a text field that can work in a form, be required and carry a description. |
