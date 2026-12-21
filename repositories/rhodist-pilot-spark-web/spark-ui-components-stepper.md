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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 8 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Code Quality

- **Debug leftovers.** Remove the 2 debug artifacts. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: ref, children. _Effort: small._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: disabled, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
    NumberFieldRoot: [0.92, 0.60]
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
| [NumberFieldRoot](../mui-base-ui/base-ui-react-numberfieldroot.md) | @base-ui/react | React | 88.6 | Both are number fields. Both have a number field that can be hidden, react to focus, take focus and work in a form. | Not found in NumberFieldRoot: what it is made of. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can be hidden, react to focus and take focus. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, take focus and work in a form. Only InputNumber has a number field that can suggest entries, and has a button that can respond to keys and take focus. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only StepperConfigurationItemView can appear only sometimes, and has a number field and text. |
| [NzInputNumber](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, react to focus and take focus. Only NzInputNumber has a number field that can scroll, show a hint and suggest entries. |
| [A11yStepper](spark-a11ystepper.md) | spark | React | 62.5 | Both have a number field that can be hidden, react to focus, take focus and work in a form. | This one is a number field and A11yStepper is a region. Only this one has room for content. Only A11yStepper has a text field that can react to pasting, carry a label and be required. |
| [PopoverDemo](../rhodist-pilot-bits-ui/docs-popoverdemo.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemo has text that can be hidden, and has a number field and a heading. |
| [PopoverDemoOverlay](../rhodist-pilot-bits-ui/docs-popoverdemooverlay.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemoOverlay has text that can be hidden, and has a number field and a heading. |
