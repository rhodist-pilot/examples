---
name: A11yInputOTP
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/InputOTP.tsx
framework: React
written or installed: written
owner: none
score: 59.71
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
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# A11yInputOTP

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yInputOTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yInputOTP"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the hardcoded string in the org's i18n function, or accept it through an input. Hardcoded strings lock the component to one language. _Effort: medium._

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
- **Dependency weight.** The component delivers 10.4 KB of code from outside its repository, most of it from @radix-ui/react-slot, class-variance-authority, @radix-ui/react-primitive. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["FormField"] --> c["A11yInputOTP"]
  p1["FormField.Label"] --> c
  p2["InputOTP"] --> c
  p3["InputOTP.Group"] --> c
  p4["InputOTP.Separator"] --> c
  p5["InputOTP.Slot"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yInputOTP
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yInputOTP: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTP: [0.60, 0.88]
    WaOtpInput: [0.44, 0.74]
    A11yStepper: [0.43, 0.55]
    A11yTextarea: [0.40, 0.54]
    A11yInput: [0.39, 0.50]
    OTPFieldInput: [0.39, 0.78]
    A11yDialog: [0.38, 0.50]
    A11yCombobox: [0.36, 0.50]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputOTP](spark-ui-components-inputotp.md) | @spark-ui/components | React | 82.3 | Both have a text field that can react to copying and check a pattern, and have a group that can be pressed and carry a description. | This one is a region and InputOTP is a group. Only this one has text that can be hidden and show content, and has a group in a region. |
| [WaOtpInput](../rhodist-pilot-webawesome/awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 73.9 | Both have a group that can be pressed, and have a text field that can react to pasting, carry a description and ask for a kind of keyboard. | This one is a region and WaOtpInput is a group. Only this one has a text field that can react to copying and check a pattern, and has a group that can carry a description. Only WaOtpInput has a group that can carry a label, and has room for content in text and text. |
| [A11yStepper](spark-a11ystepper.md) | spark | React | 62.5 | Both are regions. Both have a text field that can react to pasting, be marked invalid, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only A11yStepper has a number field that can be hidden, react to focus and take focus. |
| [A11yTextarea](spark-a11ytextarea.md) | spark | React | 62.4 | Both are regions. Both can be required, and have a text field that can carry a description, be marked invalid and respond to keys. | Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only A11yTextarea has a text field that can show content and set how many lines it shows, and has a text field in a region. |
| [A11yInput](spark-a11yinput.md) | spark | React | 59.7 | Both are regions. Both can be required, and have a text field that can carry a description, be marked invalid and respond to keys. | Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only A11yInput has a button that can announce changes, show that it is busy and take focus. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, react to pasting, be marked invalid and ask for a kind of keyboard. | This one is a region and OTPFieldInput is a text field. Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only OTPFieldInput has a text field that can be pressed and carry a label. |
| [A11yDialog](spark-a11ydialog.md) | spark | React | 59.7 | Both are regions. Both can be required, and have a text field that can carry a description, be marked invalid and respond to keys. | Only this one has a text field that can react to copying and check a pattern, and has a group that can be pressed. Only A11yDialog has text that can control another part, has a dialog that can show content, and has a region that can show content. |
| [A11yCombobox](spark-a11ycombobox.md) | spark | React | 59.7 | Both are regions. Both have a text field that can carry a description, be marked invalid, respond to keys and react to focus. | Only this one has a text field that can react to copying and check a pattern, and has a group that can carry a description. Only A11yCombobox has a list that can show that it is busy, has a text field that can be pressed, and has a list item that can be selected. |
