---
name: WaNumberInput
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/number-input/number-input.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 76.51
findings:
  - accessibility tests
  - boolean input hygiene
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input documentation
  - no known vulnerabilities
  - simple functions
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

# WaNumberInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaNumberInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaNumberInput"]{1.0000, 1.0000, 0.7762, 0.2714, 0.6308, 0.1667, 0.8917, 0.5000, 1.0000, 1.0000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 165.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 32.9 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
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

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, label, placeholder, title. Add a type to each one. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: withHint / withLabel. Combine them into a single input that lists the options. _Effort: large._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaNumberInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaNumberInput: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputNumber: [0.56, 0.43]
    InputNumber: [0.53, 0.47]
    NumberFieldRoot: [0.48, 0.72]
    Stepper: [0.41, 0.60]
    StepperConfigurationItemView: [0.37, 0.50]
    NzColorFormat: [0.32, 0.40]
    NzColorPicker: [0.31, 0.33]
    PopoverDemoTransition: [0.30, 0.20]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzInputNumber](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both are number fields. Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only NzInputNumber can react to hover, and has a number field that can scroll. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both are number fields. Both have a number field that can suggest entries, be disabled, be read-only and move in steps. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only InputNumber can react to focus and react to hover, and has a button that can respond to keys. |
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 89.9 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only NumberFieldRoot has a number field that can be hidden, react to focus and take focus. Not found in NumberFieldRoot: what it is made of. |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only Stepper has a number field that can be hidden, react to focus and take focus. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. |
| [NzColorFormat](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | This one is a number field and NzColorFormat is a text field. Only this one has a number field that can carry a description, ask for a kind of keyboard and work in a form. Only NzColorFormat has a number field that can scroll, and has a text field that can suggest entries and be disabled. |
| [NzColorPicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorpicker.md) | ng-zorro-antd | Angular | 66.5 | Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only NzColorPicker has a number field that can scroll, has a text field that can suggest entries, and has a button that can open and close. Not found in NzColorPicker: what it is for. |
| [PopoverDemoTransition](../rhodist-pilot-bits-ui/docs-popoverdemotransition.md) | docs | Svelte | 58.3 | Both are number fields. Both have a number field that can change a value and hold a value, and have text that can be hidden. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only PopoverDemoTransition has a heading. |
