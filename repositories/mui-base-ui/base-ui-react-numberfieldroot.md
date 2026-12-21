---
name: NumberFieldRoot
repository: mui/base-ui
source: number-field/root/NumberFieldRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.62
findings:
  - composed content
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - null tolerance
  - simple functions
  - small files
very similar components:
  - Stepper
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# NumberFieldRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NumberFieldRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NumberFieldRoot"]{1.0000, 1.0000, 0.8068, 1.0000, 0.8572, 0.6633, 1.0000, 0.6250, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 9 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 60. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 12 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 312 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `NumberFieldRoot.mjs:56`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldRoot.mjs:57`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldRoot.mjs:59`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **Input count.** The component takes 24 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 37834 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NumberFieldRootContext.Provider"] --> c["NumberFieldRoot"]
  c --> u0["Stepper"]
```

**Components built on NumberFieldRoot**

- [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md)

## Similarity

```mermaid
quadrantChart
    title NumberFieldRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NumberFieldRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    Stepper: [0.92, 0.40]
    InputNumber: [0.49, 0.27]
    WaNumberInput: [0.48, 0.30]
    StepperConfigurationItemView: [0.45, 0.30]
    NzInputNumber: [0.44, 0.23]
    A11yStepper: [0.42, 0.07]
    PopoverDemo: [0.32, 0.03]
    PopoverDemoOverlay: [0.32, 0.03]
```

The most similar is Stepper. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can be hidden, react to focus, take focus and work in a form. | Not found in this one: what it is made of. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 74.6 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, take focus and work in a form. Only InputNumber has a number field that can suggest entries, and has a button that can respond to keys and take focus. Not found in this one: what it is made of. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can be hidden, react to focus and take focus. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Not found in this one: what it is made of. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only StepperConfigurationItemView can appear only sometimes. Not found in this one: what it is made of. |
| [NzInputNumber](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, react to focus and take focus. Only NzInputNumber has a number field that can scroll, show a hint and suggest entries. Not found in this one: what it is made of. |
| [A11yStepper](../rhodist-pilot-spark-web/spark-a11ystepper.md) | spark | React | 62.5 | Both have a number field that can be hidden, react to focus, take focus and work in a form. | This one is a number field and A11yStepper is a region. Only A11yStepper has a text field that can react to pasting, carry a label and be required. Not found in this one: what it is made of. |
| [PopoverDemo](../rhodist-pilot-bits-ui/docs-popoverdemo.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemo has text that can be hidden. Not found in this one: what it is made of. |
| [PopoverDemoOverlay](../rhodist-pilot-bits-ui/docs-popoverdemooverlay.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemoOverlay has text that can be hidden. Not found in this one: what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
