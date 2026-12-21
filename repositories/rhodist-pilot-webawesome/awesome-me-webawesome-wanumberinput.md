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
rhodist version: source-42e1f44fabbe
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 165772 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 32912 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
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

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow. _Effort: medium._

#### API Design

- **Input count.** The component takes 20 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Typed inputs.** Add types to every public input. Untyped: hint, label, placeholder, title. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: withHint / withLabel. _Effort: large._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaNumberInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaNumberInput: [0.93, 0.50] radius: 8, color: #1a7f37
    NzInputNumber: [0.56, 0.43]
    InputNumber: [0.53, 0.47]
    NumberFieldRoot: [0.48, 0.70]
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
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 88.6 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only NumberFieldRoot has a number field that can be hidden, react to focus and take focus. Not found in NumberFieldRoot: what it is made of. |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only Stepper has a number field that can be hidden, react to focus and take focus. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. |
| [NzColorFormat](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorformat.md) | ng-zorro-antd | Angular | 70.3 | Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | This one is a number field and NzColorFormat is a text field. Only this one has a number field that can carry a description, ask for a kind of keyboard and work in a form. Only NzColorFormat has a number field that can scroll, and has a text field that can suggest entries and be disabled. |
| [NzColorPicker](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcolorpicker.md) | ng-zorro-antd | Angular | 66.5 | Both have a number field that can show a hint, suggest entries, be disabled and be read-only. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only NzColorPicker has a number field that can scroll, has a text field that can suggest entries, and has a button that can open and close. Not found in NzColorPicker: what it is for. |
| [PopoverDemoTransition](../rhodist-pilot-bits-ui/docs-popoverdemotransition.md) | docs | Svelte | 58.3 | Both are number fields. Both have a number field that can change a value and hold a value, and have text that can be hidden. | Only this one has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Only PopoverDemoTransition has a heading. |
