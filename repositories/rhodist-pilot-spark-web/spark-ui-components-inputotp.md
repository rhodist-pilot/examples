---
name: InputOTP
repository: rhodist-pilot/spark-web
source: packages/components/src/input-otp/InputOTP.tsx
framework: React
written or installed: written
owner: none
score: 82.26
findings:
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - pluralization
  - small dependency tree
  - small files
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# InputOTP

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputOTP
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["InputOTP"]{0.9091, 1.0000, 0.8287, 0.7994, 0.8000, 0.1667, 0.8625, 0.8819, 0.8000, 0.5278, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 3.4 KB of code from outside its repository, most of it from class-variance-authority, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 32721 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: className. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### API Design

- **Input count.** The component takes 19 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 495 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `InputOTP.tsx:307`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["InputOTPContext"] --> c["InputOTP"]
  c --> u0["A11yInputOTP"]
```

**Components built on InputOTP**

- [A11yInputOTP](spark-a11yinputotp.md)

## Similarity

```mermaid
quadrantChart
    title InputOTP
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputOTP: [0.93, 0.50] radius: 8, color: #1a7f37
    WaOtpInput: [0.61, 0.36]
    A11yInputOTP: [0.60, 0.12]
    OTPFieldRoot: [0.55, 0.52]
    OTPFieldInput: [0.41, 0.41]
    WaKnownDate: [0.39, 0.40]
    DateFieldInput: [0.34, 0.29]
    TimeFieldInput: [0.34, 0.29]
    NumberFieldInput: [0.31, 0.45]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaOtpInput](../rhodist-pilot-webawesome/awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 73.9 | Both are groups. Both have a group that can be pressed, and have a text field that can react to pasting, carry a description and ask for a kind of keyboard. | Only this one has a text field that can react to copying and check a pattern, and has a group that can carry a description. Only WaOtpInput has a group that can carry a label, and has text that can be hidden and show content. |
| [A11yInputOTP](spark-a11yinputotp.md) | spark | React | 59.7 | Both have a text field that can react to copying and check a pattern, and have a group that can be pressed and carry a description. | This one is a group and A11yInputOTP is a region. Only A11yInputOTP has text that can be hidden and show content, and has a group in a region. |
| [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) | @base-ui/react | React | 83.6 | Both are groups. Both have a group that can carry a description, and have a text field that can check a pattern, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can react to copying and react to pasting, and has a group that can be pressed. Only OTPFieldRoot has a text field that can be hidden, and has a group that can carry a label. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, react to pasting, be marked invalid and ask for a kind of keyboard. | This one is a group and OTPFieldInput is a text field. Only this one has a text field that can react to copying and carry a description, and has a group that can carry a description. Only OTPFieldInput has a text field that can carry a label. |
| [WaKnownDate](../rhodist-pilot-webawesome/awesome-me-webawesome-waknowndate.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can check a pattern, carry a description, be marked invalid and ask for a kind of keyboard. | Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only WaKnownDate has a date field that can take focus, be hidden and keep a value within limits. Not found in WaKnownDate: what it is for. |
| [DateFieldInput](../rhodist-pilot-bits-ui/bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and show content, and have a text field that can take focus and change a value. | Only this one has a text field that can react to copying and check a pattern, and has a group that can be pressed. Only DateFieldInput has a group that can be disabled, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [TimeFieldInput](../rhodist-pilot-bits-ui/bits-ui-timefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and show content, and have a text field that can take focus and change a value. | Only this one has a text field that can react to copying and check a pattern, and has a group that can be pressed. Only TimeFieldInput has a group that can be disabled, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both have a text field that can react to pasting, be marked invalid, ask for a kind of keyboard and suggest entries. | This one is a group and NumberFieldInput is a text field. Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only NumberFieldInput has a text field that can carry a label. |
