---
name: WaKnownDate
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/known-date/known-date.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 76.21
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form field name
  - import hygiene
  - no known vulnerabilities
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaKnownDate

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaKnownDate
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaKnownDate"]{0.8400, 1.0000, 0.7607, 0.2857, 0.8615, 0.1667, 0.8714, 0.5000, 1.0000, 1.0000, 0.7000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 58.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 11.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.4 KB of code from outside its repository, mostly from @shoelace-style/localize, nanoid. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: autocomplete, hint, label, locale, max, min, name. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._

#### Accessibility

- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 328 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaKnownDate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaKnownDate: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTP: [0.39, 0.60]
    OTPFieldRoot: [0.35, 0.62]
    WaOtpInput: [0.35, 0.47]
    A11yInputOTP: [0.35, 0.23]
    WaInput: [0.29, 0.50]
    OTPFieldInput: [0.28, 0.51]
    WaTextarea: [0.27, 0.44]
    OneTimePasswordFieldInput: [0.24, 0.47]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputOTP](../rhodist-pilot-spark-web/spark-ui-components-inputotp.md) | @spark-ui/components | React | 82.3 | Both have a text field that can check a pattern, carry a description, be marked invalid and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only InputOTP has a text field that can react to copying, and has a group that can be pressed and carry a description. Not found in this one: what it is for. |
| [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) | @base-ui/react | React | 83.6 | Both have a text field that can check a pattern, be required, ask for a kind of keyboard and suggest entries. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only OTPFieldRoot has a group that can carry a description, and has a text field that can be hidden and work in a form. Not found in this one: what it is for. |
| [WaOtpInput](awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 74.7 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only WaOtpInput has a group that can be pressed, and has a text field that can react to pasting and take focus when shown. Not found in this one: what it is for. |
| [A11yInputOTP](../rhodist-pilot-spark-web/spark-a11yinputotp.md) | spark | React | 59.7 | Both have a text field that can check a pattern, carry a description, be marked invalid and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only A11yInputOTP has a text field that can react to copying, and has a group that can be pressed and carry a description. Not found in this one: what it is for. |
| [WaInput](awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can check a pattern, be required, carry a description and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only WaInput has a text field that can keep a value within limits, move in steps and carry a label. Not found in this one: what it is for. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, be required, be marked invalid and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only OTPFieldInput has a text field that can be pressed, react to pasting and carry a label. Not found in this one: what it is for. |
| [WaTextarea](awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only WaTextarea has a text field that can carry a label, work in a form and set how many lines it shows. Not found in this one: what it is for. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both have a text field that can check a pattern, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only OneTimePasswordFieldInput has a text field that can be pressed and carry a label, and has text that can react to focus. Not found in this one: what it is for. |
