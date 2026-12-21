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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 52966 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 10458 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: hint, label, placeholder, title. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withCount / withHint / withLabel. _Effort: large._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 333 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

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
