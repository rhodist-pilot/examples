---
name: CommandInput
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/command/components/command-input.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 69.62
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - focus management
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CommandInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CommandInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["CommandInput"]{0.9333, 1.0000, 0.7286, 0.1286, 0.0000, 0.7857, 0.9167, 1.0000, 0.6000, 0.8000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: autofocus, id, ref, child. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.3 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CommandInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommandInput: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInput: [0.64, 0.61]
    SelectTrigger · radix-ui/react-select: [0.53, 0.59]
    SelectTrigger · bits-ui: [0.52, 0.42]
    SelectTrigger · base-ui/react: [0.47, 0.70]
    Dropdown: [0.40, 0.65]
    CalendarMonthSelect: [0.38, 0.42]
    CalendarYearSelect: [0.38, 0.42]
    ColorTokensConfigurationItemView: [0.38, 0.78]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can track an active item, suggest entries, control another part and carry a label. | Only this one can appear only sometimes, and has room for content. Only ComboboxInput has a combo box that can react to focus, respond to keys and take focus. |
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 75.0 | Both are combo boxes. Both have a combo box that can suggest entries, control another part, open and close and change a value. | Only this one has a combo box that can track an active item and carry a label, and has room for content. Only SelectTrigger · @radix-ui/react-select has a combo box that can be pressed, be required and respond to keys. |
| [SelectTrigger · bits-ui](bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can track an active item, control another part, open and close and change a value. | Only this one has a combo box that can suggest entries and carry a label. Only SelectTrigger · bits-ui has a combo box that can open a popup, be pressed and respond to keys. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can control another part, carry a label, open and close and change a value. | Only this one can appear only sometimes, and has a combo box that can track an active item and suggest entries. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and be pressed. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only Dropdown can be pressed, and has a menu that can open and close and show content. |
| [CalendarMonthSelect](bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only CalendarMonthSelect has an option that can hold a value and be selected, and has a combo box that can show content. |
| [CalendarYearSelect](bits-ui-calendaryearselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only CalendarYearSelect has an option that can hold a value and be selected, and has a combo box that can show content. |
| [ColorTokensConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colortokensconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only ColorTokensConfigurationItemView has a list in a combo box. |
