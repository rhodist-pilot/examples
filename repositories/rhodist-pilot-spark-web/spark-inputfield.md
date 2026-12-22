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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, value, onValueChange, name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 10.4 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
