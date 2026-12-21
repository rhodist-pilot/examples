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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: autofocus, id, ref, child. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.3 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title CommandInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CommandInput: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInput: [0.64, 0.61]
    SelectTrigger · radix-ui/react-select: [0.53, 0.57]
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
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 73.9 | Both are combo boxes. Both have a combo box that can suggest entries, control another part, open and close and change a value. | Only this one has a combo box that can track an active item and carry a label, and has room for content. Only SelectTrigger · @radix-ui/react-select has a combo box that can be pressed, be required and respond to keys. |
| [SelectTrigger · bits-ui](bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can track an active item, control another part, open and close and change a value. | Only this one has a combo box that can suggest entries and carry a label. Only SelectTrigger · bits-ui has a combo box that can open a popup, be pressed and respond to keys. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can control another part, carry a label, open and close and change a value. | Only this one can appear only sometimes, and has a combo box that can track an active item and suggest entries. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and be pressed. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only Dropdown can be pressed, and has a menu that can open and close and show content. |
| [CalendarMonthSelect](bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only CalendarMonthSelect has an option that can hold a value and be selected, and has a combo box that can show content. |
| [CalendarYearSelect](bits-ui-calendaryearselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can carry a label, change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only CalendarYearSelect has an option that can hold a value and be selected, and has a combo box that can show content. |
| [ColorTokensConfigurationItemView](../rhodist-pilot-spark-ios/sparkdemo-colortokensconfigurationitemview.md) | SparkDemo | SwiftUI | 86.7 | Both are combo boxes. Both can appear only sometimes, and have a combo box that can change a value and hold a value. | Only this one has a combo box that can track an active item, suggest entries and control another part. Only ColorTokensConfigurationItemView has a list in a combo box. |
