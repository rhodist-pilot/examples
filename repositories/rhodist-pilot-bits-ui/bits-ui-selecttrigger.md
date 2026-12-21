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
rhodist version: source-42e1f44fabbe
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

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, child, children, type. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: id, ref, child, children, type. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 158.1 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 57777 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._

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
    SelectTrigger · radix-ui/react-select: [0.60, 0.66]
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
| [SelectTrigger · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selecttrigger.md) | @radix-ui/react-select | React | 73.9 | Both are combo boxes. Both have a combo box that can be pressed, respond to keys, control another part and be disabled. | Only this one has a combo box that can open a popup and track an active item, and has room for content in a combo box. Only SelectTrigger · @radix-ui/react-select can appear elsewhere on the page, and has a combo box that can be required and suggest entries. |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can track an active item, respond to keys, control another part and be disabled. | Only this one has a combo box that can open a popup and be pressed, and has room for content in a combo box. Only ComboboxInput has a combo box that can react to focus, take focus and suggest entries. |
| [CommandInput](bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can track an active item, control another part, open and close and change a value. | Only this one has a combo box that can open a popup, be pressed and respond to keys. Only CommandInput has a combo box that can suggest entries and carry a label. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can open a popup, be pressed, control another part and show content. | Only this one has a combo box that can track an active item, respond to keys and be disabled. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, be required and react to focus. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be disabled, show content, change a value and hold a value. | Only this one has a combo box that can open a popup, be pressed and track an active item. Only Select.Items has a combo box that can work in a form, be required and carry a label. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can track an active item, respond to keys, control another part and be disabled. | Only this one has room for content in a combo box. Only ComboboxVirtualized has an option that can hold a value, and has a combo box that can react to focus and take focus. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both can be pressed, and have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can open a popup, track an active item and respond to keys. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [CalendarMonthSelect](bits-ui-calendarmonthselect.md) | bits-ui | Svelte | 65.0 | Both are combo boxes. Both have a combo box that can show content, change a value and hold a value, and have room for content in a combo box. | Only this one has a combo box that can open a popup, be pressed and track an active item. Only CalendarMonthSelect has an option that can hold a value and be selected, and has a combo box that can carry a label. |
