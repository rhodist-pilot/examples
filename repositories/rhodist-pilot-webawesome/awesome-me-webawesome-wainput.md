---
name: WaInput
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/input/input.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 76.17
findings:
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input documentation
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - small files
  - state coverage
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

# WaInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaInput"]{1.0000, 1.0000, 0.8048, 0.2762, 0.8615, 0.1667, 0.7736, 0.5000, 1.0000, 0.5000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 168.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 33.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: title. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 21 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 320 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input count.** The component takes 30 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, label, placeholder, title. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withClear / withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaInput: [0.93, 0.50] radius: 8, color: #1a7f37
    WaTextarea: [0.63, 0.45]
    WaTagInput: [0.50, 0.50]
    OTPFieldInput: [0.50, 0.51]
    OneTimePasswordFieldInput: [0.48, 0.47]
    ComboboxInput: [0.44, 0.56]
    Combobox.Input: [0.42, 0.56]
    PinInput: [0.41, 0.43]
    NumberFieldInput: [0.41, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaTextarea](awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and carry a description. | Only this one has a text field that can keep a value within limits, move in steps and check a pattern. Only WaTextarea can announce changes, and has a text field that can set how many lines it shows and react to focus. |
| [WaTagInput](awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both are text fields. Both have a text field that can carry a description, ask for a kind of keyboard, suggest entries and respond to keys. | Only this one has a text field that can keep a value within limits, move in steps and check a pattern. Only WaTagInput has a list that can be pressed, carry a label and react to focus. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can check a pattern, carry a label, work in a form and be required. | Only this one has a text field that can keep a value within limits, move in steps and carry a description. Only OTPFieldInput has a text field that can be pressed, react to pasting and be marked invalid. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can check a pattern, carry a label, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can keep a value within limits, move in steps and work in a form. Only OneTimePasswordFieldInput has a text field that can be pressed, and has text that can react to focus and respond to keys. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and respond to keys. | Only this one has a text field that can keep a value within limits, move in steps and check a pattern. Only ComboboxInput has a text field that can react to focus, and has text that can take focus and carry a label. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, carry a description, respond to keys and be read-only. | Only this one has a text field that can keep a value within limits, move in steps and check a pattern. Only Combobox.Input has a text field that can be pressed, be marked invalid and react to focus. |
| [PinInput](../rhodist-pilot-bits-ui/bits-ui-pininput.md) | bits-ui | Svelte | 71.9 | Both are text fields. Both have a text field that can check a pattern, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a text field that can keep a value within limits, move in steps and carry a label. Only PinInput has a text field that can react to hover, react to pasting and react to focus. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can carry a label, be required, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can keep a value within limits, move in steps and check a pattern. Only NumberFieldInput has a text field that can react to pasting, be marked invalid and react to focus. |
