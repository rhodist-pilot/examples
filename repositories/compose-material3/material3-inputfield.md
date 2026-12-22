---
name: InputField
repository: compose/material3
source: commonMain/androidx/compose/material3/SearchBar.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 82.17
findings:
  - component description
  - controlled uncontrolled support
  - few inputs
  - few runtime dependencies
  - few todos
  - form integration
  - input defaults
  - input naming
  - loading state handling
  - simple functions
  - small files
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# InputField

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title InputField
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["InputField"]{1.0000, 1.0000, 0.6958, 0.5714, 0.5477, 0.6750, 1.0000, 0.7500, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **File size.** The component is 2088 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 20. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: placeholder (slot), leadingIcon (slot), trailingIcon (slot), prefix (slot), suffix (slot). _Effort: large._
- **Input count.** The component takes 18 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["DetectClickFromInteractionSource"] --> c["InputField"]
  p1["LaunchedEffect"] --> c
```

## Similarity

```mermaid
quadrantChart
    title InputField
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    InputField: [0.93, 0.50] radius: 8, color: #1a7f37
    NumberFieldInput: [0.64, 0.45]
    Stepper.Input: [0.64, 0.39]
    FieldControl: [0.60, 0.53]
    Input: [0.60, 0.46]
    SparkTextEditor: [0.58, 0.52]
    TextField: [0.58, 0.45]
    ComboboxInput: [0.55, 0.46]
    Combobox.Input: [0.54, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NumberFieldInput](../mui-base-ui/base-ui-react-numberfieldinput.md) | @base-ui/react | React | 79.4 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, respond to keys and react to focus. | Only this one can appear elsewhere on the page. Only NumberFieldInput has a text field that can react to pasting, be required and be marked invalid. |
| [Stepper.Input](../rhodist-pilot-spark-web/spark-ui-components-stepper-input.md) | @spark-ui/components | React | 75.3 | Both are text fields. Both have a text field that can carry a label, ask for a kind of keyboard, respond to keys and react to focus. | Only this one can appear elsewhere on the page. Only Stepper.Input has a text field that can react to pasting, be required and be marked invalid. |
| [FieldControl](../mui-base-ui/base-ui-react-fieldcontrol.md) | @base-ui/react | React | 84.0 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be disabled. | Only this one can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard and be read-only. Only FieldControl has a text field that can work in a form and take focus when shown. |
| [Input](../mui-base-ui/base-ui-react-input.md) | @base-ui/react | React | 79.8 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be disabled. | Only this one can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard and be read-only. Only Input can show content, and has a text field that can work in a form and take focus when shown. |
| [SparkTextEditor](../rhodist-pilot-spark-ios/sparkcomponenttextinput-sparktexteditor.md) | SparkComponentTextInput | SwiftUI | 83.2 | Both are text fields. Both have a text field that can carry a label, react to focus, be disabled and change a value. | Only this one has a text field that can ask for a kind of keyboard, respond to keys and be read-only. Only SparkTextEditor has a text field that can be hidden. |
| [TextField](../rhodist-pilot-spark-ios/sparkdemo-textfield.md) | SparkDemo | SwiftUI | 79.4 | Both are text fields. Both have a text field that can ask for a kind of keyboard, react to focus, change a value and hold a value. | Only this one has a text field that can carry a label, respond to keys and be read-only. |
| [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) | @base-ui/react | React | 79.7 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard. Only ComboboxInput has a text field that can work in a form and be required, and has text that can take focus. |
| [Combobox.Input](../rhodist-pilot-spark-web/spark-ui-components-combobox-input.md) | @spark-ui/components | React | 79.7 | Both are text fields. Both have a text field that can carry a label, respond to keys, react to focus and be read-only. | Only this one can appear elsewhere on the page, and has a text field that can ask for a kind of keyboard. Only Combobox.Input has a text field that can be pressed, carry a description and be marked invalid. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
