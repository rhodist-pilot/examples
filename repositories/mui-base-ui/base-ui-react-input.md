---
name: Input
repository: mui/base-ui
source: input/Input.mjs
framework: React
written or installed: installed
author: MUI Team
score: 79.78
findings:
  - component description
  - composed content
  - few runtime dependencies
  - import hygiene
  - input defaults
  - null tolerance
very similar components:
  - FieldControl
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Input

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Input
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Input"]{1.0000, 0.8571, 0.5714, 0.8572, 0.9167, 1.0000, 0.0000, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 65.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Field.Control"] --> c["Input"]
```

## Similarity

```mermaid
quadrantChart
    title Input
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Input · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    FieldControl: [0.89, 0.57]
    NzCronExpressionInput: [0.65, 0.30]
    InputField: [0.60, 0.54]
    SparkTextEditor: [0.59, 0.56]
    ComboboxInput: [0.56, 0.50]
    Input · spark-ui/components: [0.51, 0.51]
    FormControl: [0.51, 0.43]
    SliderBubbleInput: [0.51, 0.37]
```

The most similar is FieldControl. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FieldControl](base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can carry a label, work in a form, take focus when shown and respond to keys. | Only this one can show content. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both are text fields. Both have a text field that can work in a form, react to focus, be disabled and change a value. | Only this one has a text field that can carry a label, take focus when shown and respond to keys. |
| [InputField](../compose-material3/material3-inputfield.md) | material3 | Jetpack Compose | 82.2 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be disabled. | Only this one can show content, and has a text field that can work in a form and take focus when shown. Only InputField can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard and be read-only. |
| [SparkTextEditor](../rhodist-pilot-spark-ios/sparkcomponenttextinput-sparktexteditor.md) | SparkComponentTextInput | SwiftUI | 83.2 | Both are text fields. Both have a text field that can carry a label, react to focus, be disabled and change a value. | Only this one has a text field that can work in a form, take focus when shown and respond to keys. Only SparkTextEditor has a text field that can be hidden. |
| [ComboboxInput](base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, work in a form, respond to keys and react to focus. | Only this one has a text field that can take focus when shown. Only ComboboxInput has a text field that can be required and be read-only, and has text that can take focus. |
| [Input · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-input.md) | @spark-ui/components | React | 80.7 | Both are text fields. Both have a text field that can work in a form, respond to keys, be disabled and change a value. | Only this one has a text field that can carry a label, take focus when shown and react to focus. Only Input · @spark-ui/components has a text field that can be required, carry a description and be marked invalid. |
| [FormControl](../rhodist-pilot-primitives/radix-ui-react-form-formcontrol.md) | @radix-ui/react-form | React | 75.4 | Both are text fields. Both have a text field that can carry a label, work in a form, change a value and hold a value. | Only this one has a text field that can take focus when shown, respond to keys and react to focus. Only FormControl has a text field that can carry a description and be marked invalid. |
| [SliderBubbleInput](../rhodist-pilot-primitives/radix-ui-react-slider-sliderbubbleinput.md) | @radix-ui/react-slider | React | 71.9 | Both are text fields. Both have a text field that can work in a form, change a value and hold a value. | Only this one has a text field that can carry a label, take focus when shown and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
