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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 167997 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 33585 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 4.4 KB of code from outside its repository, most of it from @shoelace-style/localize. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title. _Effort: small._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 21. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 320 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### API Design

- **Input count.** The component takes 30 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: hint, label, placeholder, title. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withClear / withHint / withLabel. _Effort: large._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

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
