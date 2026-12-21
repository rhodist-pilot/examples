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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 53677 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 425 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: autocomplete, format, hint, label. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaOtpInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaOtpInput: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTP: [0.61, 0.64]
    OTPFieldRoot: [0.51, 0.64]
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
| [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) | @base-ui/react | React | 82.4 | Both are groups. Both have a text field that can be required, ask for a kind of keyboard and suggest entries, and have a group that can carry a label. | Only this one has a group that can be pressed, and has a text field that can react to pasting and carry a description. Only OTPFieldRoot has a group that can carry a description, and has a text field that can check a pattern and be hidden. |
| [WaTextarea](awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | This one is a group and WaTextarea is a text field. Only this one has a group that can be pressed, and has a text field that can react to pasting and respond to keys. Only WaTextarea has a text field that can work in a form, set how many lines it shows and show a hint. |
| [A11yInputOTP](../rhodist-pilot-spark-web/spark-a11yinputotp.md) | spark | React | 59.7 | Both have a group that can be pressed, and have a text field that can react to pasting, carry a description and ask for a kind of keyboard. | This one is a group and A11yInputOTP is a region. Only this one has a group that can carry a label, and has room for content in text and text. Only A11yInputOTP has a text field that can react to copying and check a pattern, and has a group that can carry a description. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both have a text field that can react to pasting, be required, ask for a kind of keyboard and suggest entries. | This one is a group and NumberFieldInput is a text field. Only this one has a group that can be pressed, and has a text field that can carry a description and limit its length. Only NumberFieldInput has a text field that can be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both have a text field that can react to pasting, be required, ask for a kind of keyboard and suggest entries. | This one is a group and Stepper.Input is a text field. Only this one has a group that can be pressed, and has a text field that can carry a description and limit its length. Only Stepper.Input has a text field that can be marked invalid. |
| [WaTagInput](awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both have a text field that can react to pasting, carry a description, ask for a kind of keyboard and suggest entries. | This one is a group and WaTagInput is a text field. Only this one has a text field that can be required and limit its length, and has a group that can carry a label. Only WaTagInput has a list that can be pressed, carry a label and react to focus. |
| [WaInput](awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | This one is a group and WaInput is a text field. Only this one has a group that can be pressed, and has a text field that can react to pasting and react to focus. Only WaInput has a text field that can keep a value within limits, move in steps and check a pattern. |
