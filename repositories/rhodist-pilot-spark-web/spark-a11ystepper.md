---
name: A11yStepper
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Stepper.tsx
framework: React
written or installed: written
owner: none
score: 62.52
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
rhodist version: source-253f0ffe9790
---

# A11yStepper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yStepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yStepper"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.3750, 1.0000}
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
- **Dependency weight.** The component brings in 164.6 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Stepper"] --> c["A11yStepper"]
  p1["Stepper.DecrementButton"] --> c
  p2["Stepper.IncrementButton"] --> c
  p3["Stepper.Input"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yStepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yStepper: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yInputOTP: [0.43, 0.45]
    NumberFieldRoot: [0.42, 0.96]
    A11yTextarea: [0.40, 0.50]
    A11yInput: [0.36, 0.45]
    NumberFieldInput: [0.36, 0.78]
    Stepper.Input: [0.36, 0.71]
    Stepper: [0.35, 0.84]
    A11YLabel: [0.34, 0.69]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yInputOTP](spark-a11yinputotp.md) | spark | React | 59.7 | Both are regions. Both have a text field that can react to pasting, be marked invalid, ask for a kind of keyboard and suggest entries. | Only this one has a number field that can be hidden, react to focus and take focus. Only A11yInputOTP has a text field that can react to copying, and has a group that can be pressed and carry a description. |
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 89.9 | Both have a number field that can be hidden, react to focus, take focus and work in a form. | This one is a region and NumberFieldRoot is a number field. Only this one has a text field that can react to pasting, carry a label and be required. Not found in NumberFieldRoot: what it is made of. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a number field that can be hidden, react to focus and take focus. Only A11yTextarea has a text field that can work in a form, carry a description and show content. |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both have a text field that can be required, be marked invalid, respond to keys and be read-only. | Only this one has a number field that can be hidden, react to focus and take focus. Only A11yInput has a text field that can work in a form and carry a description, and has a button that can announce changes. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | This one is a region and NumberFieldInput is a text field. Only this one has a number field that can be hidden, react to focus and take focus. |
| [Stepper.Input](spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both have a text field that can react to pasting, carry a label, be required and be marked invalid. | This one is a region and Stepper.Input is a text field. Only this one has a number field that can be hidden, react to focus and take focus. |
| [Stepper](spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both have a number field that can be hidden, react to focus, take focus and work in a form. | This one is a region and Stepper is a number field. Only this one has a text field that can react to pasting, carry a label and be required. Only Stepper has room for content. |
| [A11YLabel](../rhodist-pilot-spark-ios/spark-a11ylabel.md) | Spark | UIKit | 73.7 | Both are regions. Both can be hidden, have a text field that can be required, and have a text field in a region and a region. | Only this one has a number field that can be hidden, react to focus and take focus. Only A11YLabel has a text field that can show a hint. |
