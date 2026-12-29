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
rhodist version: source-104857db1256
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

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: it isn't published in a form teams can import parts of. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### Code Quality

- **File size.** The component is 2088 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 20 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._

#### API Design

- **Input naming.** Inputs that don't follow the organization's naming convention: placeholder (slot), leadingIcon (slot), trailingIcon (slot), prefix (slot), suffix (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 18 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
