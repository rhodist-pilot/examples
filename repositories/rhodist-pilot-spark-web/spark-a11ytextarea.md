---
name: A11yTextarea
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Textarea.tsx
framework: React
written or installed: written
owner: none
score: 62.38
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yTextarea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yTextarea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yTextarea"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 10.4 KB of code from outside its repository, mostly from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Check"] --> c["A11yTextarea"]
  p1["PenOutline"] --> c
  p2["Textarea"] --> c
  p3["TextareaGroup"] --> c
  p4["TextareaGroup.LeadingIcon"] --> c
  p5["TextareaGroup.TrailingIcon"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yTextarea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yTextarea: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yInput: [0.61, 0.45]
    Textarea: [0.58, 0.81]
    InputField: [0.49, 0.46]
    Input: [0.49, 0.80]
    A11yDialog: [0.49, 0.45]
    A11yFormField: [0.48, 0.38]
    A11yInputOTP: [0.40, 0.46]
    A11yStepper: [0.40, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field that can show content and set how many lines it shows. Only A11yInput has a button that can announce changes, show that it is busy and take focus. |
| [Textarea](spark-ui-components-textarea.md) | @spark-ui/components | React | 81.1 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | This one is a region and Textarea is a text field. Only this one has text that can show content, and has a text field in a region and an icon in a region. |
| [InputField](spark-inputfield.md) | spark | React | 60.1 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field that can show content and set how many lines it shows, and has text that can show content. Only InputField has a text field and room for content. Not found in InputField: what it is for. |
| [Input](spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both have a text field that can work in a form, be required, carry a description and be marked invalid. | This one is a region and Input is a text field. Only this one has a text field that can show content and set how many lines it shows, and has text that can show content. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both have a text field that can work in a form, be required, carry a description and be marked invalid. | Only this one has a text field that can set how many lines it shows, and has an icon that can draw a picture. Only A11yDialog has text that can control another part, has a dialog that can show content, and has a region that can show content. |
| [A11yFormField](spark-a11yformfield.md) | spark | React | 55.2 | Both are regions. Both have a text field that can work in a form, be required and carry a description, and have text that can show content. | Only this one has a text field that can be marked invalid, show content and set how many lines it shows. |
| [A11yInputOTP](spark-a11yinputotp.md) | spark | React | 59.7 | Both are regions. Both can be required, and have a text field that can carry a description, be marked invalid and respond to keys. | Only this one has a text field that can show content and set how many lines it shows, and has a text field in a region. Only A11yInputOTP has a text field that can react to copying, and has a group that can be pressed and carry a description. |
| [A11yStepper](spark-a11ystepper.md) | spark | React | 62.5 | Both are regions. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a text field that can work in a form, carry a description and show content. Only A11yStepper has a number field that can be hidden, react to focus and take focus. |
