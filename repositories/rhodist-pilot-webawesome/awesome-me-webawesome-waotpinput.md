---
name: WaOtpInput
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/otp-input/otp-input.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 73.89
findings:
  - changelog
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - form field name
  - form integration
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - pluralization
  - simple functions
  - small files
  - state coverage
  - translatable text
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# WaOtpInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaOtpInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaOtpInput"]{0.8400, 1.0000, 0.8429, 0.5000, 0.8308, 0.1667, 0.7695, 0.5000, 0.6000, 0.4000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 53.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 425 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: autocomplete, format, hint, label. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaOtpInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaOtpInput: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTP: [0.61, 0.64]
    OTPFieldRoot: [0.51, 0.66]
    WaTextarea: [0.44, 0.48]
    A11yInputOTP: [0.44, 0.26]
    NumberFieldInput: [0.36, 0.59]
    Stepper.Input: [0.36, 0.52]
    WaTagInput: [0.36, 0.54]
    WaInput: [0.36, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputOTP](../rhodist-pilot-spark-web/spark-ui-components-inputotp.md) | @spark-ui/components | React | 82.3 | Both are groups. Both have a group that can be pressed, and have a text field that can react to pasting, carry a description and ask for a kind of keyboard. | Only this one has a group that can carry a label, and has text that can be hidden and show content. Only InputOTP has a text field that can react to copying and check a pattern, and has a group that can carry a description. |
| [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) | @base-ui/react | React | 83.6 | Both are groups. Both have a text field that can be required, ask for a kind of keyboard and suggest entries, and have a group that can carry a label. | Only this one has a group that can be pressed, and has a text field that can react to pasting and carry a description. Only OTPFieldRoot has a group that can carry a description, and has a text field that can check a pattern and be hidden. |
| [WaTextarea](awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | This one is a group and WaTextarea is a text field. Only this one has a group that can be pressed, and has a text field that can react to pasting and respond to keys. Only WaTextarea has a text field that can work in a form, set how many lines it shows and show a hint. |
| [A11yInputOTP](../rhodist-pilot-spark-web/spark-a11yinputotp.md) | spark | React | 59.7 | Both have a group that can be pressed, and have a text field that can react to pasting, carry a description and ask for a kind of keyboard. | This one is a group and A11yInputOTP is a region. Only this one has a group that can carry a label, and has room for content in text and text. Only A11yInputOTP has a text field that can react to copying and check a pattern, and has a group that can carry a description. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both have a text field that can react to pasting, be required, ask for a kind of keyboard and suggest entries. | This one is a group and NumberFieldInput is a text field. Only this one has a group that can be pressed, and has a text field that can carry a description and limit its length. Only NumberFieldInput has a text field that can be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both have a text field that can react to pasting, be required, ask for a kind of keyboard and suggest entries. | This one is a group and Stepper.Input is a text field. Only this one has a group that can be pressed, and has a text field that can carry a description and limit its length. Only Stepper.Input has a text field that can be marked invalid. |
| [WaTagInput](awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both have a text field that can react to pasting, carry a description, ask for a kind of keyboard and suggest entries. | This one is a group and WaTagInput is a text field. Only this one has a text field that can be required and limit its length, and has a group that can carry a label. Only WaTagInput has a list that can be pressed, carry a label and react to focus. |
| [WaInput](awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | This one is a group and WaInput is a text field. Only this one has a group that can be pressed, and has a text field that can react to pasting and react to focus. Only WaInput has a text field that can keep a value within limits, move in steps and check a pattern. |
