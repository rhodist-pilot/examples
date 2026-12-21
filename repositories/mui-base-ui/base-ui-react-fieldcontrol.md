---
name: FieldControl
repository: mui/base-ui
source: field/control/FieldControl.mjs
framework: React
written or installed: installed
author: MUI Team
score: 84.05
findings:
  - composed content
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components:
  - Input
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FieldControl

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FieldControl
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FieldControl"]{1.0000, 1.0000, 0.8889, 0.6571, 0.8572, 0.7292, 1.0000, 0.3000, 0.6000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: defaultValue, id, name, value, disabled, autoFocus. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 25. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `FieldControl.mjs:30`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `FieldControl.mjs:31`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `FieldControl.mjs:39`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["FieldControl"] --> u0["Input"]
```

**Components built on FieldControl**

- [Input](base-ui-react-input.md)

## Similarity

```mermaid
quadrantChart
    title FieldControl
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FieldControl: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · base-ui/react: [0.89, 0.43]
    NzCronExpressionInput: [0.65, 0.23]
    InputField: [0.60, 0.47]
    SparkTextEditor: [0.59, 0.49]
    ComboboxInput: [0.56, 0.43]
    Input · spark-ui/components: [0.51, 0.44]
    FormControl: [0.51, 0.36]
    SliderBubbleInput: [0.51, 0.30]
```

The most similar is Input · @base-ui/react. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Input · @base-ui/react](base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can carry a label, work in a form, take focus when shown and respond to keys. | Only Input · @base-ui/react can show content. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can work in a form, react to focus, be disabled and change a value. | Only this one has a text field that can carry a label, take focus when shown and respond to keys. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be disabled. | Only this one has a text field that can work in a form and take focus when shown. Only InputField can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard and be read-only. |
| [SparkTextEditor](../rhodist-pilot-spark-ios/sparkcomponenttextinput-sparktexteditor.md) | SparkComponentTextInput | SwiftUI | 83.2 | Both are text fields. Both have a text field that can carry a label, react to focus, be disabled and change a value. | Only this one has a text field that can work in a form, take focus when shown and respond to keys. Only SparkTextEditor has a text field that can be hidden. |
| [ComboboxInput](base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, work in a form, respond to keys and react to focus. | Only this one has a text field that can take focus when shown. Only ComboboxInput has a text field that can be required and be read-only, and has text that can take focus. |
| [Input · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can work in a form, respond to keys, be disabled and change a value. | Only this one has a text field that can carry a label, take focus when shown and react to focus. Only Input · @spark-ui/components has a text field that can be required, carry a description and be marked invalid. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field that can carry a label, work in a form, change a value and hold a value. | Only this one has a text field that can take focus when shown, respond to keys and react to focus. Only FormControl has a text field that can carry a description and be marked invalid. |
| [SliderBubbleInput](../rhodist-pilot-primitives/radix-ui-react-slider-sliderbubbleinput.md) | @radix-ui/react-slider | React | 71.9 | Both are text fields. Both have a text field that can work in a form, change a value and hold a value. | Only this one has a text field that can carry a label, take focus when shown and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
