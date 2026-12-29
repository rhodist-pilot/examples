---
name: InputField
repository: rhodist-pilot/spark-web
source: e2e/components/form/fields/InputField.tsx
framework: React
written or installed: written
owner: none
score: 60.15
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - license compatibility
  - null tolerance
  - small dependency tree
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# InputField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["InputField"]{1.0000, 1.0000, 0.7619, 0.0714, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.2500, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: defaultValue, value, onValueChange, name. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 10.4 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FormField"] --> c["InputField"]
  p1["FormField.ErrorMessage"] --> c
  p2["FormField.Label"] --> c
  p3["Input"] --> c
  c --> u0["DialogForm"]
  c --> u1["DrawerForm"]
```

**Components built on InputField**

- [DialogForm](spark-dialogform.md)
- [DrawerForm](spark-drawerform.md)

## Similarity

```mermaid
quadrantChart
    title InputField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputField: [0.93, 0.50] radius: 8, color: #1a7f37
    Input: [0.71, 0.84]
    Textarea: [0.61, 0.85]
    A11yTextarea: [0.49, 0.54]
    FormControl: [0.42, 0.75]
    A11yInput: [0.40, 0.49]
    NumberFieldInput: [0.39, 0.82]
    Stepper.Input: [0.39, 0.75]
    Combobox.Input: [0.39, 0.83]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input](spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one can show content, and has room for content. Not found in this one: what it is for. |
| [Textarea](spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has room for content. Only Textarea has a text field that can show content and set how many lines it shows. Not found in this one: what it is for. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field and room for content. Only A11yTextarea has a text field that can show content and set how many lines it shows, and has text that can show content. Not found in this one: what it is for. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both have a text field that can work in a form, carry a description, be marked invalid and change a value. | Only this one has a text field that can be required, respond to keys and be read-only. Only FormControl has a text field that can carry a label. Not found in this one: what it is for. |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field and room for content. Only A11yInput has a button that can announce changes, show that it is busy and take focus. Not found in this one: what it is for. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form and carry a description, and has room for content. Only NumberFieldInput has a text field that can react to pasting, carry a label and ask for a kind of keyboard. Not found in this one: what it is for. |
| [Stepper.Input](spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form and carry a description, and has room for content. Only Stepper.Input has a text field that can react to pasting, carry a label and ask for a kind of keyboard. Not found in this one: what it is for. |
| [Combobox.Input](spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both have a text field that can carry a description, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form and be required, and has room for content. Only Combobox.Input has a text field that can be pressed, carry a label and react to focus. Not found in this one: what it is for. |
