---
name: OTPFieldRoot
repository: mui/base-ui
source: otp-field/root/OTPFieldRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.37
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# OTPFieldRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OTPFieldRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["OTPFieldRoot"]{1.0000, 1.0000, 0.8026, 0.5217, 0.8572, 0.6550, 1.0000, 0.5909, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-describedby, aria-labelledby. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 45. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 9 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 342 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `OTPFieldRoot.mjs:56`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `OTPFieldRoot.mjs:57`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `OTPFieldRoot.mjs:58`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input count.** The component takes 23 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 43649 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 5.8 KB of code from outside its repository, most of it from @floating-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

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
    InputOTP: [0.55, 0.50]
    WaOtpInput: [0.51, 0.36]
    DateFieldInput: [0.43, 0.29]
    TimeFieldInput: [0.43, 0.29]
    OTPFieldInput: [0.37, 0.40]
    A11yInputOTP: [0.35, 0.12]
    WaKnownDate: [0.35, 0.40]
    FieldsetRoot: [0.35, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [InputOTP](../rhodist-pilot-spark-web/spark-ui-components-inputotp.md) | @spark-ui/components | React | 82.3 | Both are groups. Both have a group that can carry a description, and have a text field that can check a pattern, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can be hidden, and has a group that can carry a label. Only InputOTP has a text field that can react to copying and react to pasting, and has a group that can be pressed. |
| [WaOtpInput](../rhodist-pilot-webawesome/awesome-me-webawesome-waotpinput.md) | @awesome.me/webawesome | Lit | 73.9 | Both are groups. Both have a text field that can be required, ask for a kind of keyboard and suggest entries, and have a group that can carry a label. | Only this one has a group that can carry a description, and has a text field that can check a pattern and be hidden. Only WaOtpInput has a group that can be pressed, and has a text field that can react to pasting and carry a description. |
| [DateFieldInput](../rhodist-pilot-bits-ui/bits-ui-datefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and carry a label, and have a text field that can be hidden and take focus. | Only this one has a text field that can check a pattern, work in a form and be required. Only DateFieldInput has a group that can be disabled, and has a checkbox that can be hidden and hold a value. |
| [TimeFieldInput](../rhodist-pilot-bits-ui/bits-ui-timefieldinput.md) | bits-ui | Svelte | 69.8 | Both are groups. Both have a group that can carry a description and carry a label, and have a text field that can be hidden and take focus. | Only this one has a text field that can check a pattern, work in a form and be required. Only TimeFieldInput has a group that can be disabled, and has a checkbox that can be hidden and hold a value. |
| [OTPFieldInput](base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both have a text field that can check a pattern, work in a form, be required and ask for a kind of keyboard. | This one is a group and OTPFieldInput is a text field. Only this one has a group that can carry a description and show content, and has a text field that can be hidden. Only OTPFieldInput has a text field that can be pressed, react to pasting and be marked invalid. |
| [A11yInputOTP](../rhodist-pilot-spark-web/spark-a11yinputotp.md) | spark | React | 59.7 | Both have a group that can carry a description, and have a text field that can check a pattern, ask for a kind of keyboard and suggest entries. | This one is a group and A11yInputOTP is a region. Only this one has a text field that can be hidden, and has a group that can carry a label. Only A11yInputOTP has a text field that can react to copying and react to pasting, and has a group that can be pressed. |
| [WaKnownDate](../rhodist-pilot-webawesome/awesome-me-webawesome-waknowndate.md) | @awesome.me/webawesome | Lit | 76.2 | Both have a text field that can check a pattern, be required, ask for a kind of keyboard and suggest entries. | Only this one has a group that can carry a description, and has a text field that can be hidden and work in a form. Only WaKnownDate has a date field that can take focus, be hidden and keep a value within limits. Not found in WaKnownDate: what it is for. |
| [FieldsetRoot](base-ui-react-fieldsetroot.md) | @base-ui/react | React | 83.2 | Both are groups. Both can be disabled, and have a group that can carry a label and show content. | Only this one has a group that can carry a description, and has a text field that can check a pattern and be hidden. Only FieldsetRoot has a group that can be disabled. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
