---
name: WaTextarea
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/textarea/textarea.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 72.9
findings:
  - accessibility tests
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input documentation
  - labels from page
  - loading state handling
  - no known vulnerabilities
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

# WaTextarea

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTextarea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaTextarea"]{0.8636, 1.0000, 0.7910, 0.2743, 0.6000, 0.1667, 0.9075, 0.5000, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 53.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 10.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: title. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, label, placeholder, title. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withCount / withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 333 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaTextarea
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTextarea: [0.93, 0.50] radius: 8, color: #1a7f37
    WaInput: [0.63, 0.55]
    OTPFieldInput: [0.49, 0.56]
    ComboboxInput: [0.49, 0.61]
    Combobox.Input: [0.48, 0.61]
    WaTagInput: [0.48, 0.55]
    OneTimePasswordFieldInput: [0.48, 0.53]
    NumberFieldInput: [0.47, 0.61]
    Stepper.Input: [0.47, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaInput](awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and carry a description. | Only this one can announce changes, and has a text field that can set how many lines it shows and react to focus. Only WaInput has a text field that can keep a value within limits, move in steps and check a pattern. |
| [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md) | @base-ui/react | React | 76.6 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and ask for a kind of keyboard. | Only this one has a text field that can carry a description, set how many lines it shows and take focus when shown. Only OTPFieldInput has a text field that can be pressed, check a pattern and react to pasting. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, work in a form, be required and react to focus. | Only this one has a text field that can carry a description, ask for a kind of keyboard and set how many lines it shows. Only ComboboxInput has a text field that can respond to keys, and has text that can take focus and carry a label. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, carry a description, react to focus and be read-only. | Only this one has a text field that can work in a form, be required and ask for a kind of keyboard. Only Combobox.Input has a text field that can be pressed, be marked invalid and respond to keys. |
| [WaTagInput](awesome-me-webawesome-wataginput.md) | @awesome.me/webawesome | Lit | 76.0 | Both are text fields. Both have a text field that can carry a description, ask for a kind of keyboard, suggest entries and react to focus. | Only this one has a text field that can carry a label, work in a form and be required. Only WaTagInput has a list that can be pressed, carry a label and react to focus. |
| [OneTimePasswordFieldInput](../rhodist-pilot-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) | @radix-ui/react-one-time-password-field | React | 74.6 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, suggest entries and limit its length. | Only this one has a text field that can work in a form, be required and carry a description. Only OneTimePasswordFieldInput has a text field that can be pressed and check a pattern, and has text that can react to focus. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can carry a label, be required, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can work in a form, carry a description and set how many lines it shows. Only NumberFieldInput has a text field that can react to pasting, be marked invalid and respond to keys. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can carry a label, be required, ask for a kind of keyboard and suggest entries. | Only this one has a text field that can work in a form, carry a description and set how many lines it shows. Only Stepper.Input has a text field that can react to pasting, be marked invalid and respond to keys. |
