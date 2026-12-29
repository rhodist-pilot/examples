---
name: WaTagInput
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/tag-input/tag-input.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 76.04
findings:
  - boolean input hygiene
  - changelog
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - loading state handling
  - no known vulnerabilities
  - pluralization
  - semantic elements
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

# WaTagInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaTagInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaTagInput"]{0.9655, 1.0000, 0.7746, 0.5000, 0.8308, 0.1667, 0.6636, 0.5000, 0.8000, 0.6000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 212.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 40.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.4 KB of code from outside its repository, mostly from @shoelace-style/localize. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 581 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### API Design

- **Input count.** The component takes 23 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: delimiter, hint, inputValue, label, placeholder. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withClear / withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaTagInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaTagInput: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTimePicker: [0.56, 0.42]
    NzDatePicker: [0.51, 0.46]
    WaInput: [0.50, 0.50]
    Combobox.Input: [0.48, 0.56]
    WaTextarea: [0.48, 0.45]
    NumberFieldInput: [0.47, 0.56]
    Stepper.Input: [0.47, 0.49]
    Input: [0.44, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzTimePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztimepicker.md) | ng-zorro-antd | Angular | 71.1 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and be read-only. | Only this one has a list that can carry a label, react to focus and respond to keys. Only NzTimePicker can appear elsewhere on the page. |
| [NzDatePicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzdatepicker.md) | ng-zorro-antd | Angular | 73.5 | Both are text fields. Both have a text field that can suggest entries, respond to keys, react to focus and be read-only. | Only this one has a list that can carry a label, react to focus and respond to keys. Only NzDatePicker can appear elsewhere on the page, has a list item that can react to hover, and has a button that can be disabled. |
| [WaInput](awesome-me-webawesome-wainput.md) | @awesome.me/webawesome | Lit | 76.2 | Both are text fields. Both have a text field that can carry a description, ask for a kind of keyboard, suggest entries and respond to keys. | Only this one has a list that can be pressed, carry a label and react to focus. Only WaInput has a text field that can keep a value within limits, move in steps and check a pattern. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a description, be marked invalid, respond to keys and react to focus. | Only this one has a list that can be pressed, carry a label and react to focus. Only Combobox.Input has a text field that can carry a label. |
| [WaTextarea](awesome-me-webawesome-watextarea.md) | @awesome.me/webawesome | Lit | 72.9 | Both are text fields. Both have a text field that can carry a description, ask for a kind of keyboard, suggest entries and react to focus. | Only this one has a list that can be pressed, carry a label and react to focus. Only WaTextarea has a text field that can carry a label, work in a form and be required. |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can react to pasting, be marked invalid, ask for a kind of keyboard and suggest entries. | Only this one has a list that can be pressed, carry a label and react to focus. Only NumberFieldInput has a text field that can carry a label and be required. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can react to pasting, be marked invalid, ask for a kind of keyboard and suggest entries. | Only this one has a list that can be pressed, carry a label and react to focus. Only Stepper.Input has a text field that can carry a label and be required. |
| [Input](../react-component-input/rc-component-input-input.md) | @rc-component/input | React | 75.7 | Both are text fields. Both have a text field that can suggest entries, respond to keys and react to focus, and have a button that can take focus. | Only this one has a list that can be pressed, carry a label and react to focus. |
