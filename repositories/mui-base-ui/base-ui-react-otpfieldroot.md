---
name: OTPFieldRoot
repository: mui/base-ui
source: otp-field/root/OTPFieldRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.61
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# OTPFieldRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OTPFieldRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["OTPFieldRoot"]{1.0000, 1.0000, 0.8026, 0.5217, 0.8572, 0.6550, 1.0000, 0.5909, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: aria-describedby, aria-labelledby. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 45 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 9 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 342 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `OTPFieldRoot.mjs:56`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `OTPFieldRoot.mjs:57`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `OTPFieldRoot.mjs:58`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 43.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CompositeList"] --> c["OTPFieldRoot"]
  p1["OTPFieldRootContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title OTPFieldRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OTPFieldRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    InputOTP: [0.55, 0.48]
    WaOtpInput: [0.51, 0.35]
    DateFieldInput: [0.43, 0.27]
    TimeFieldInput: [0.43, 0.27]
    OTPFieldInput: [0.37, 0.38]
    A11yInputOTP: [0.35, 0.10]
    WaKnownDate: [0.35, 0.38]
    FieldsetRoot: [0.35, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputOTP](../rhodist-pilot-spark-web/spark-ui-components-inputotp.md) | @spark-ui/components | React | 82.3 | Both are groups. Both have a group that can carry a description, and have a text field that can check a pattern, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can be hidden, and has a group that can carry a label. Only InputOTP has a text field that can react to copying and react to pasting, and has a group that can be pressed. |
| [WaOtpInput](../rhodist-pilot-webawesome/awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 74.7 | Both are groups. Both have a text field that can be required, ask for a kind of keyboard and suggest entries, and have a group that can carry a label. | Only this one has a group that can carry a description, and has a text field that can check a pattern and be hidden. Only WaOtpInput has a group that can be pressed, and has a text field that can react to pasting and carry a description. |
| [DateFieldInput](../rhodist-pilot-bits-ui/bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and carry a label, and have a text field that can be hidden and take focus. | Only this one has a text field that can check a pattern, work in a form and be required. Only DateFieldInput has a group that can be disabled, and has a checkbox that can be hidden and hold a value. |
| [TimeFieldInput](../rhodist-pilot-bits-ui/bits-ui-timefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and carry a label, and have a text field that can be hidden and take focus. | Only this one has a text field that can check a pattern, work in a form and be required. Only TimeFieldInput has a group that can be disabled, and has a checkbox that can be hidden and hold a value. |
| [OTPFieldInput](base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, work in a form, be required and ask for a kind of keyboard. | This one is a group and OTPFieldInput is a text field. Only this one has a group that can carry a description and show content, and has a text field that can be hidden. Only OTPFieldInput has a text field that can be pressed, react to pasting and be marked invalid. |
| [A11yInputOTP](../rhodist-pilot-spark-web/spark-a11yinputotp.md) | spark | React | 59.7 | Both have a group that can carry a description, and have a text field that can check a pattern, ask for a kind of keyboard and suggest entries. | This one is a group and A11yInputOTP is a region. Only this one has a text field that can be hidden, and has a group that can carry a label. Only A11yInputOTP has a text field that can react to copying and react to pasting, and has a group that can be pressed. |
| [WaKnownDate](../rhodist-pilot-webawesome/awesome-me-webawesome-waknowndate.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can check a pattern, be required, ask for a kind of keyboard and suggest entries. | Only this one has a group that can carry a description, and has a text field that can be hidden and work in a form. Only WaKnownDate has a date field that can take focus, be hidden and keep a value within limits. Not found in WaKnownDate: what it is for. |
| [FieldsetRoot](base-ui-react-fieldsetroot.md) | @base-ui/react | React | 84.2 | Both are groups. Both can be disabled, and have a group that can carry a label and show content. | Only this one has a group that can carry a description, and has a text field that can check a pattern and be hidden. Only FieldsetRoot has a group that can be disabled. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
