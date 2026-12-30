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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 3.4 KB of code from outside its repository, mostly from class-variance-authority, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 32.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 19 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 495 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `InputOTP.tsx:307`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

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
    WaOtpInput: [0.61, 0.37]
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
| [WaOtpInput](../rhodist-pilot-webawesome/awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 74.7 | Both are groups. Both have a group that can be pressed, and have a text field that can react to pasting, carry a description and ask for a kind of keyboard. | Only this one has a text field that can react to copying and check a pattern, and has a group that can carry a description. Only WaOtpInput has a group that can carry a label, and has text that can be hidden and show content. |
| [A11yInputOTP](spark-a11yinputotp.md) | spark | React | 59.7 | Both have a text field that can react to copying and check a pattern, and have a group that can be pressed and carry a description. | This one is a group and A11yInputOTP is a region. Only A11yInputOTP has text that can be hidden and show content, and has a group in a region. |
| [OTPFieldRoot](../mui-base-ui/base-ui-react-otpfieldroot.md) | @base-ui/react | React | 83.6 | Both are groups. Both have a group that can carry a description, and have a text field that can check a pattern, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can react to copying and react to pasting, and has a group that can be pressed. Only OTPFieldRoot has a text field that can be hidden, and has a group that can carry a label. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, react to pasting, be marked invalid and ask for a kind of keyboard. | This one is a group and OTPFieldInput is a text field. Only this one has a text field that can react to copying and carry a description, and has a group that can carry a description. Only OTPFieldInput has a text field that can carry a label. |
| [WaKnownDate](../rhodist-pilot-webawesome/awesome-me-webawesome-waknowndate.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can check a pattern, carry a description, be marked invalid and ask for a kind of keyboard. | Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only WaKnownDate has a date field that can take focus, be hidden and keep a value within limits. Not found in WaKnownDate: what it is for. |
| [DateFieldInput](../rhodist-pilot-bits-ui/bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and show content, and have a text field that can take focus and change a value. | Only this one has a text field that can react to copying and check a pattern, and has a group that can be pressed. Only DateFieldInput has a group that can be disabled, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [TimeFieldInput](../rhodist-pilot-bits-ui/bits-ui-timefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and show content, and have a text field that can take focus and change a value. | Only this one has a text field that can react to copying and check a pattern, and has a group that can be pressed. Only TimeFieldInput has a group that can be disabled, has a text field that can be hidden, and has a checkbox that can be hidden. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both have a text field that can react to pasting, be marked invalid, ask for a kind of keyboard and suggest entries. | This one is a group and NumberFieldInput is a text field. Only this one has a text field that can react to copying, and has a group that can be pressed and carry a description. Only NumberFieldInput has a text field that can carry a label. |
