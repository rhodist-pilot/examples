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
rhodist version: source-28849daf2d67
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 164.6 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
