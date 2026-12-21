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
rhodist version: source-42e1f44fabbe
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

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 10.4 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
