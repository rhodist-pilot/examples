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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 58346 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 11583 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.4 KB of code from outside its repository, most of it from @shoelace-style/localize, nanoid. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### API Design

- **Input count.** The component takes 16 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: autocomplete, hint, label, locale, max, min, name. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withHint / withLabel. _Effort: large._

#### Accessibility

- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 328 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaKnownDate
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaKnownDate: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTP: [0.39, 0.60]
    OTPFieldRoot: [0.35, 0.60]
    WaOtpInput: [0.35, 0.46]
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
| [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) | @base-ui/react | React | 82.4 | Both have a text field that can check a pattern, be required, ask for a kind of keyboard and suggest entries. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only OTPFieldRoot has a group that can carry a description, and has a text field that can be hidden and work in a form. Not found in this one: what it is for. |
| [WaOtpInput](awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 73.9 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only WaOtpInput has a group that can be pressed, and has a text field that can react to pasting and take focus when shown. Not found in this one: what it is for. |
| [A11yInputOTP](../rhodist-pilot-spark-web/spark-a11yinputotp.md) | spark | React | 59.7 | Both have a text field that can check a pattern, carry a description, be marked invalid and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only A11yInputOTP has a text field that can react to copying, and has a group that can be pressed and carry a description. Not found in this one: what it is for. |
| [WaInput](awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can check a pattern, be required, carry a description and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only WaInput has a text field that can keep a value within limits, move in steps and carry a label. Not found in this one: what it is for. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, be required, be marked invalid and ask for a kind of keyboard. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only OTPFieldInput has a text field that can be pressed, react to pasting and carry a label. Not found in this one: what it is for. |
| [WaTextarea](awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both have a text field that can be required, carry a description, ask for a kind of keyboard and suggest entries. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only WaTextarea has a text field that can carry a label, work in a form and set how many lines it shows. Not found in this one: what it is for. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both have a text field that can check a pattern, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a date field that can take focus, be hidden and keep a value within limits. Only OneTimePasswordFieldInput has a text field that can be pressed and carry a label, and has text that can react to focus. Not found in this one: what it is for. |
