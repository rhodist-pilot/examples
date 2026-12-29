---
name: Stepper
repository: rhodist-pilot/spark-web
source: packages/components/src/stepper/Stepper.tsx
framework: React
written or installed: written
owner: none
score: 82.67
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - no debug output
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - NumberFieldRoot
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Stepper

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Stepper
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Stepper"]{1.0000, 1.0000, 0.8572, 0.7570, 0.8308, 0.1667, 0.7500, 0.8819, 1.0000, 0.1111, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 8 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Code Quality

- **Debug leftovers.** The component contains 2 debugging statements left over from development. Remove it. _Effort: small._
- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: ref, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NumberField.Root"] --> c["Stepper"]
  p1["StepperContext"] --> c
  c --> u0["A11yStepper"]
```

**Components built on Stepper**

- [A11yStepper](spark-a11ystepper.md)

## Similarity

```mermaid
quadrantChart
    title Stepper
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Stepper: [0.93, 0.50] radius: 8, color: #1a7f37
    NumberFieldRoot: [0.92, 0.62]
    WaNumberInput: [0.41, 0.40]
    InputNumber: [0.41, 0.37]
    StepperConfigurationItemView: [0.38, 0.40]
    NzInputNumber: [0.37, 0.33]
    A11yStepper: [0.35, 0.16]
    PopoverDemo: [0.27, 0.09]
    PopoverDemoOverlay: [0.27, 0.09]
```

The most similar is NumberFieldRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 89.9 | Both are number fields. Both have a number field that can be hidden, react to focus, take focus and work in a form. | Not found in NumberFieldRoot: what it is made of. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can be hidden, react to focus and take focus. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, take focus and work in a form. Only InputNumber has a number field that can suggest entries, and has a button that can respond to keys and take focus. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only StepperConfigurationItemView can appear only sometimes, and has a number field and text. |
| [NzInputNumber](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, react to focus and take focus. Only NzInputNumber has a number field that can scroll, show a hint and suggest entries. |
| [A11yStepper](spark-a11ystepper.md) | spark | React | 62.5 | Both have a number field that can be hidden, react to focus, take focus and work in a form. | This one is a number field and A11yStepper is a region. Only this one has room for content. Only A11yStepper has a text field that can react to pasting, carry a label and be required. |
| [PopoverDemo](../rhodist-pilot-bits-ui/docs-popoverdemo.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemo has text that can be hidden, and has a number field and a heading. |
| [PopoverDemoOverlay](../rhodist-pilot-bits-ui/docs-popoverdemooverlay.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemoOverlay has text that can be hidden, and has a number field and a heading. |
