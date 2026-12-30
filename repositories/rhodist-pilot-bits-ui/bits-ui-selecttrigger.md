---
name: SelectTrigger
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/select/components/select-trigger.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.56
findings:
  - component description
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
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SelectTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["SelectTrigger"]{0.9333, 1.0000, 0.4000, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.4000, 0.8000, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: id, ref, child, children, type. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: id, ref, child, children, type. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 158.1 KB of code from outside its repository, mostly from runed, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 57.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FloatingLayer.Anchor"] --> c["SelectTrigger"]
```

## Similarity

```mermaid
quadrantChart
    title SelectTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectTrigger · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectTrigger · radix-ui/react-select: [0.60, 0.67]
    ComboboxInput: [0.57, 0.69]
    CommandInput: [0.52, 0.58]
    SelectTrigger · base-ui/react: [0.51, 0.78]
    Select.Items: [0.43, 0.70]
    ComboboxVirtualized: [0.39, 0.35]
    Dropdown: [0.38, 0.73]
    CalendarMonthSelect: [0.36, 0.51]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 75.0 | Both are combo boxes. Both have a combo box that can be pressed, respond to keys, control another part and be disabled. | Only this one has a combo box that can open a popup and track an active item, and has room for content in a combo box. Only SelectTrigger · @radix-ui/react-select can appear elsewhere on the page, and has a combo box that can be required and suggest entries. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can track an active item, respond to keys, control another part and be disabled. | Only this one has a combo box that can open a popup and be pressed, and has room for content in a combo box. Only ComboboxInput has a combo box that can react to focus, take focus and suggest entries. |
| [CommandInput](bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can track an active item, control another part, open and close and change a value. | Only this one has a combo box that can open a popup, be pressed and respond to keys. Only CommandInput has a combo box that can suggest entries and carry a label. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can open a popup, be pressed, control another part and show content. | Only this one has a combo box that can track an active item, respond to keys and be disabled. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, be required and react to focus. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be disabled, show content, change a value and hold a value. | Only this one has a combo box that can open a popup, be pressed and track an active item. Only Select.Items has a combo box that can work in a form, be required and carry a label. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can track an active item, respond to keys, control another part and be disabled. | Only this one has room for content in a combo box. Only ComboboxVirtualized has an option that can hold a value, and has a combo box that can react to focus and take focus. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both can be pressed, and have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can open a popup, track an active item and respond to keys. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [CalendarMonthSelect](bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can show content, change a value and hold a value, and have room for content in a combo box. | Only this one has a combo box that can open a popup, be pressed and track an active item. Only CalendarMonthSelect has an option that can hold a value and be selected, and has a combo box that can carry a label. |
