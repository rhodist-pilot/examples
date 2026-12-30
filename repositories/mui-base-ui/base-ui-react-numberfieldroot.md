---
name: NumberFieldRoot
repository: mui/base-ui
source: number-field/root/NumberFieldRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 89.86
findings:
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
rhodist version: source-253f0ffe9790
---

# NumberFieldRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NumberFieldRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NumberFieldRoot"]{1.0000, 1.0000, 0.8068, 1.0000, 0.8572, 0.6633, 1.0000, 0.6250, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 9 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 60 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 12 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 312 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `NumberFieldRoot.mjs:56`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldRoot.mjs:57`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `NumberFieldRoot.mjs:59`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input count.** The component takes 24 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 37.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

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
    Stepper: [0.92, 0.38]
    InputNumber: [0.49, 0.26]
    WaNumberInput: [0.48, 0.28]
    StepperConfigurationItemView: [0.45, 0.28]
    NzInputNumber: [0.44, 0.21]
    A11yStepper: [0.42, 0.04]
    PopoverDemo: [0.32, 0.03]
    PopoverDemoOverlay: [0.32, 0.03]
```

The most similar is Stepper. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Stepper](../rhodist-pilot-spark-web/spark-ui-components-stepper.md) | @spark-ui/components | React | 82.7 | Both are number fields. Both have a number field that can be hidden, react to focus, take focus and work in a form. | Not found in this one: what it is made of. |
| [InputNumber](../react-component-input-number/rc-component-input-number-inputnumber.md) | @rc-component/input-number | React | 75.3 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, take focus and work in a form. Only InputNumber has a number field that can suggest entries, and has a button that can respond to keys and take focus. Not found in this one: what it is made of. |
| [WaNumberInput](../rhodist-pilot-webawesome/awesome-me-webawesome-wanumberinput.md) | @awesome.me/webawesome | Lit | 76.5 | Both are number fields. Both have a number field that can work in a form, be required, be disabled and be read-only. | Only this one has a number field that can be hidden, react to focus and take focus. Only WaNumberInput has a number field that can take focus when shown, carry a description and ask for a kind of keyboard. Not found in this one: what it is made of. |
| [StepperConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-stepperconfigurationitemview.md) | SparkDemo | SwiftUI | 76.7 | Both are number fields. Both have a number field that can move in steps, keep a value within limits, change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only StepperConfigurationItemView can appear only sometimes. Not found in this one: what it is made of. |
| [NzInputNumber](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzinputnumber.md) | ng-zorro-antd | Angular | 72.3 | Both are number fields. Both have a number field that can be disabled, be read-only, move in steps and keep a value within limits. | Only this one has a number field that can be hidden, react to focus and take focus. Only NzInputNumber has a number field that can scroll, show a hint and suggest entries. Not found in this one: what it is made of. |
| [A11yStepper](../rhodist-pilot-spark-web/spark-a11ystepper.md) | spark | React | 62.5 | Both have a number field that can be hidden, react to focus, take focus and work in a form. | This one is a number field and A11yStepper is a region. Only A11yStepper has a text field that can react to pasting, carry a label and be required. Not found in this one: what it is made of. |
| [PopoverDemo](../rhodist-pilot-bits-ui/docs-popoverdemo.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemo has text that can be hidden. Not found in this one: what it is made of. |
| [PopoverDemoOverlay](../rhodist-pilot-bits-ui/docs-popoverdemooverlay.md) | docs | Svelte | 58.3 | Both are number fields. Both can be hidden, and have a number field that can change a value and hold a value. | Only this one has a number field that can be hidden, react to focus and take focus. Only PopoverDemoOverlay has text that can be hidden. Not found in this one: what it is made of. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
